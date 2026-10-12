`docker-compose-ubuntu-pgsql.yml` moved from `postgres:12` to `postgres:16`.
A PostgreSQL 16 container refuses to start on a PostgreSQL 12 data directory
("database files are incompatible with server"), so existing installs must run
`pg_upgrade` once. Fresh installs need nothing.

The Alpine stack runs PostgreSQL 17 and is not covered here.

Tested with: `postgres:12` → `tianon/postgres-upgrade:12-to-16` → `postgres:16`,
cluster created with `--encoding=SQL_ASCII`.

Conventions below (adjust if you changed them): compose service `bareos-db`,
data directory `/data/pgsql/data`, superuser `$DB_ADMIN_USER` from `.env`
(default `postgres`; if you use another one such as `root`, put it in `SU`).

```bash
export SU=postgres              # = DB_ADMIN_USER in .env
export OLD=/data/pgsql/data     # PG12 data (stays untouched)
export NEW=/data/pgsql/16/data  # PG16 data (created by the upgrade)
```

## Checklist

- [ ] Maintenance window, no backup jobs running
- [ ] Logical dump taken and verified
- [ ] Tarball of the data directory taken
- [ ] `pg_upgrade` finished without errors
- [ ] `pg_hba.conf` rule added to the new cluster
- [ ] Stack started on PG16, `status dir` OK, collations refreshed
- [ ] Test job + catalog restore check
- [ ] Old data kept until you are satisfied

## 1. Stop everything and back up

Stop **all** Bareos services (not only the director) so nothing writes to the
catalog, then keep only the database up for the dump:

```bash
docker compose -f docker-compose-ubuntu-pgsql.yml stop
docker compose -f docker-compose-ubuntu-pgsql.yml up -d bareos-db
docker compose -f docker-compose-ubuntu-pgsql.yml exec -T bareos-db \
  pg_dumpall -U "$SU" > bareos-pg12-$(date +%F).sql
echo "dump exit: $?"; ls -lh bareos-pg12-*.sql      # must be non-empty
tail -3 bareos-pg12-*.sql                           # should end with "PostgreSQL database cluster dump complete"
docker compose -f docker-compose-ubuntu-pgsql.yml stop bareos-db
```

Then take a cold copy of the data directory:

```bash
sudo tar -C "$(dirname $OLD)" -czf pgdata-pg12-$(date +%F).tgz "$(basename $OLD)"
```

## 2. Run pg_upgrade

The new directory must be owned by uid 999 (the `postgres` user in the image)
with mode 700:

```bash
sudo mkdir -p "$NEW" && sudo chown 999:999 "$NEW" && sudo chmod 700 "$NEW"
```

Run the upgrade. **The new cluster must be created with the same encoding as
the old one** (`SQL_ASCII`, required by the Bareos catalog), and with the same
superuser name, otherwise `pg_upgrade` aborts on an encoding mismatch:

```bash
docker run --rm \
  -e POSTGRES_INITDB_ARGS="-U $SU --encoding=SQL_ASCII" \
  -v "$OLD":/var/lib/postgresql/12/data \
  -v "$NEW":/var/lib/postgresql/16/data \
  tianon/postgres-upgrade:12-to-16
```

Use `--link` (add it as an extra argument after the image name) only if you
accept losing the ability to roll back: it makes the old and new clusters share
files. The default copy mode keeps `$OLD` intact and needs free space equal to
the database size.

> `tianon/postgres-upgrade` is published for amd64 only (Ubuntu images here are
> amd64-only too). On an arm64 host add `--platform linux/amd64` (needs emulation).

Success ends with "Upgrade Complete". The output also mentions
`update_extensions.sql` if extensions need updating. Bareos uses none, but if
the file exists in `$NEW`, run it (`psql -U $SU -f update_extensions.sql`).
**Do not run `delete_old_cluster.sh` yet.**

## 3. Allow connections from the other containers

`pg_upgrade` does not carry over `pg_hba.conf`; the new cluster only accepts
local `trust` connections, so the director would be refused. Re-add the rule
the official image normally adds, keeping `md5` so the existing password
hashes keep working:

```bash
echo "host all all all md5" | sudo tee -a "$NEW/pg_hba.conf"
```

(Hardening option: scope it to your compose subnet, e.g.
`host all all 172.16.0.0/12 md5`.)

Passwords stay MD5-hashed after the upgrade and still work on PG16, where MD5
is deprecated but supported. To move to SCRAM later, set
`password_encryption=scram-sha-256` and re-set each role's password; do this as
a separate change.

## 4. Switch the stack to the new data directory

In `docker-compose-ubuntu-pgsql.yml` (already `postgres:16@sha256:…` if you
pulled the latest repo) change the `bareos-db` volume:

```yaml
    volumes:
      - /data/pgsql/16/data:/var/lib/postgresql/data
```

(Alternatively, after the backup, move `$OLD` aside and `mv $NEW $OLD` to keep
the original path.)

```bash
docker compose -f docker-compose-ubuntu-pgsql.yml up -d --wait
docker compose -f docker-compose-ubuntu-pgsql.yml exec bareos-db psql -U "$SU" -Atc "select version(); show server_encoding;"
```

Expect `PostgreSQL 16…` and `SQL_ASCII`. Leave `DB_INIT=false` and
`DB_UPDATE=false` in the director.

## 5. Post-upgrade maintenance

Statistics are not transferred:

```bash
docker compose -f docker-compose-ubuntu-pgsql.yml exec bareos-db \
  vacuumdb -U "$SU" --all --analyze-in-stages
```

The glibc in the PG16 image differs from the PG12 image, so PostgreSQL will
warn about a collation version mismatch. Reindex and refresh the recorded
version for every database you can connect to (`bareos`, `postgres`,
`template1`, and the `$SU` database used by the healthcheck if different):

```bash
for db in bareos postgres template1; do
  docker compose -f docker-compose-ubuntu-pgsql.yml exec -T bareos-db psql -U "$SU" -d "$db" \
    -c "REINDEX DATABASE $db;" -c "ALTER DATABASE $db REFRESH COLLATION VERSION;"
done
```

Verify:

```bash
docker compose -f docker-compose-ubuntu-pgsql.yml exec bareos-dir bconsole <<< "status dir"
```

Run a small backup job and list jobs/volumes to confirm the catalog is intact.

## 6. Clean up

Only after several days of normal operation: delete the old data directory
(`$OLD`, or run the generated `delete_old_cluster.sh` from the upgrade) and
the tarball/dump.

## Rollback

Copy mode leaves `$OLD` untouched:

```bash
docker compose -f docker-compose-ubuntu-pgsql.yml down
# restore the previous compose file (postgres:12@sha256:2f2a8c2a7d10862e7fba2602e304523554f9df8244c632dafe2628ccb398fb5c, volume /data/pgsql/data)
docker compose -f docker-compose-ubuntu-pgsql.yml up -d
```

If `$OLD` was modified, restore from the tarball or the `pg_dumpall` dump.

## Troubleshooting

| Symptom | Cause / fix |
|:--|:--|
| `database files are incompatible with server` | `postgres:16` started on the PG12 directory; point the volume at `$NEW`. |
| `pg_upgrade`: encoding mismatch / `lc_collate` mismatch | New cluster not created with `--encoding=SQL_ASCII`; empty `$NEW`, rerun with `POSTGRES_INITDB_ARGS` as above. |
| `data directory … has wrong ownership` | `chown 999:999 $NEW && chmod 700 $NEW` (and `$OLD` must be owned by 999 too). |
| `no pg_hba.conf entry for host …` | Step 3 skipped. |
| `password authentication failed` | Superuser name differs from the one in `.env`; recreate `$NEW` with the right `-U`. |
| `collation version mismatch` warning | Step 5 REINDEX + REFRESH COLLATION VERSION. |
| `$NEW` not empty on rerun | `pg_upgrade` needs an empty target: `sudo rm -rf $NEW/* $NEW/.[!.]*` and retry. |
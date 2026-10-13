# Upgrade the Ubuntu stack's PostgreSQL (12 → 16 → 17 → 18)

> **Which section do I need?** `docker-compose-ubuntu-pgsql.yml` now runs
> PostgreSQL **17**. The director images support catalog servers 16, 17 and 18
> (`23-alpine`: 16 and 17 only). Pick your path:
>
> | You are on | Go to |
> |:--|:--|
> | 12 | Sections 1–6 below (12 → 16), then [Upgrade 16 → 17](#upgrade-16--17). Or jump straight to 17: use `tianon/postgres-upgrade:12-to-17` in step 2 and `postgres:17` everywhere else. |
> | 16 | [Upgrade 16 → 17](#upgrade-16--17) |
> | 17 | Nothing to do. Optional: [Upgrade 17 → 18](#upgrade-17--18) |
>
> Steps 1 (backup), 3 (`pg_hba.conf`), 5 (post-upgrade maintenance), 6 (cleanup)
> and Rollback are identical for every hop; only the `pg_upgrade` command, the
> directories and the compose volume change.

`docker-compose-ubuntu-pgsql.yml` moved from `postgres:12` to `postgres:16`.
A PostgreSQL 16 container refuses to start on a PostgreSQL 12 data directory
("database files are incompatible with server"), so existing installs must run
`pg_upgrade` once. Fresh installs need nothing.

Tested with: `postgres:12` → `tianon/postgres-upgrade:12-to-16` → `postgres:16`,
cluster created with `--encoding=SQL_ASCII`.

Conventions below (adjust if you changed them): compose service `bareos-db`,
data directory `/data/pgsql/data`, superuser `$DB_ADMIN_USER` from `.env`
(default `postgres`; if you use another one such as `root`, put it in `SU`).

```bash
export SU=postgres              # DB_ADMIN_USER in .env
export OLD=/data/pgsql/data     # PG12 data (stays untouched)
export NEW=/data/pgsql/16/data  # PG16 data (created by the upgrade)
```
**Note:** DB Admin user it might be `root` in older installation, verify with `docker inspect bareos-bareos-db-1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep '^POSTGRES_USER='`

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

Run the upgrade. The new cluster must be created with the same encoding as
the old one (`SQL_ASCII`, required by the Bareos catalog), and with the same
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

Success ends with "Upgrade Complete".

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
| `old cluster does not use data checksums but the new one does` (17 → 18) | PG18 `initdb` enables checksums by default. Add `--no-data-checksums` to `POSTGRES_INITDB_ARGS` and empty the target. |
| `Error: in 18+, these Docker images are configured to store database data …` | PG18 image started with the volume at `/var/lib/postgresql/data`; mount it at `/var/lib/postgresql`. |
| `$NEW` not empty on rerun | `pg_upgrade` needs an empty target: `sudo rm -rf $NEW/* $NEW/.[!.]*` and retry. |

## Upgrade 16 → 17

Same procedure as above (backup, `pg_upgrade`, `pg_hba.conf`, switch volume,
maintenance), with these differences. The new cluster must again be created
with `SQL_ASCII` and the same superuser name:

```bash
export SU=postgres
export OLD=/data/pgsql/16/data    # PG16 data (or /data/pgsql/data if you never moved it)
export NEW=/data/pgsql/17/data    # PG17 data (created by the upgrade)
sudo mkdir -p "$NEW" && sudo chown 999:999 "$NEW" && sudo chmod 700 "$NEW"

docker run --rm \
  -e POSTGRES_INITDB_ARGS="-U $SU --encoding=SQL_ASCII" \
  -v "$OLD":/var/lib/postgresql/16/data \
  -v "$NEW":/var/lib/postgresql/17/data \
  tianon/postgres-upgrade:16-to-17
```

Then add `host all all all md5` to `$NEW/pg_hba.conf` (step 3), and in
`docker-compose-ubuntu-pgsql.yml` use `postgres:17` with:

```yaml
    volumes:
      - /data/pgsql/17/data:/var/lib/postgresql/data
```

PG16 and PG17 ship the same glibc, so the collation-version warning from step 5
normally does not appear for this hop.

## Upgrade 17 → 18

Optional: the director images already back up PG16/17/18, so you can stay on 17.

PostgreSQL 18 images keep data in `/var/lib/postgresql/18/docker` and refuse a
volume mounted at the old `/var/lib/postgresql/data`. Mount the volume at
`/var/lib/postgresql` instead. The 18 initdb also enables data checksums by
default, which makes `pg_upgrade` abort against a cluster without them, so pass
`--no-data-checksums` (you can enable them later with `pg_checksums`).

```bash
export SU=postgres
export OLD=/data/pgsql/17/data    # PG17 data
export NEW=/data/pgsql/pg18       # becomes the volume root; the cluster lands in $NEW/18/docker
sudo mkdir -p "$NEW/18" && sudo chown 999:999 "$NEW/18" && sudo chmod 700 "$NEW/18"

docker run --rm \
  -e POSTGRES_INITDB_ARGS="-U $SU --encoding=SQL_ASCII --no-data-checksums" \
  -v "$OLD":/var/lib/postgresql/17/data \
  -v "$NEW/18":/var/lib/postgresql/18 \
  tianon/postgres-upgrade:17-to-18
```

(`tianon/postgres-upgrade:17-to-18` already writes the new cluster to
`/var/lib/postgresql/18/docker`, the location the `postgres:18` image expects.)

Add `host all all all md5` to `$NEW/18/docker/pg_hba.conf` (step 3), then in
`docker-compose-ubuntu-pgsql.yml`:

```yaml
    image: postgres:18
    volumes:
      - /data/pgsql/pg18:/var/lib/postgresql     # was ...:/var/lib/postgresql/data
```

After starting, run the post-upgrade maintenance from step 5. PG18 only needs
`vacuumdb --all --analyze-in-stages --missing-stats-only`.

> **Tested** (Docker Desktop, amd64 images, named volumes, cluster created with
> `SQL_ASCII`, role `bareos` + 1000-row table): 12 → 17, 16 → 17 and 17 → 18
> all end with "Upgrade Complete"; the new server reports `SQL_ASCII`, the data
> is intact, and remote logins are refused until the `pg_hba.conf` rule from
> step 3 is added.


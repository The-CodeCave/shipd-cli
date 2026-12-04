# Backups, restore, dumps and imports

Restore a Compose volume only when the user asks: it replaces the volume's
contents, so never start one on your own initiative.

## Choose the source

- A backup: list them with `shipd backups list --volume <name> --non-interactive`
  (MCP `backups`) and pick a `completed` entry's `bk_` ID. A source that is
  `stale`, `unavailable` or `not_configured` is not "no backups": report its
  state and stop.
- The previous volume: `--previous` switches back to the volume the last
  restore replaced, while it is still kept (the window the approval named).

## Ask, approve, run

```
shipd restore <volume> --from <bk_id> --non-interactive
shipd restore <volume> --previous --non-interactive
```

MCP `restore` takes `volume` plus exactly one of `backup_id` or
`previous: true`.

1. The first call answers `action_required`. Nothing has changed. The action
   page shows what is replaced, the backup's time, which services stop during
   the switch, and how long the current volume is kept. Hand the link and code
   to the user through the actions route in SKILL.md; never approve it yourself.
2. After the human approves, run the same command again. It starts the restore
   and answers `shipd.restore/v1` with the operation's `op_id` and state.
3. Run the same command again to read progress. `completed` means the restored
   volume serves; `failed_before_swap` means the volume was not changed;
   `failed_after_swap` names the switch back to run.

## Repeat safely

The same command always answers its own restore, a finished one included, so
a lost response never asks twice or reverses a switch. To restore again after a
finished restore, add `--after <op_id>` (MCP `after`) with that restore's ID;
the outcome text prints the exact command, including the switch back as
`shipd restore <volume> --previous --after <op_id>`.

## Refusals

- `VOLUME_RESTORE_IN_PROGRESS`: a restore of the volume is open or running.
  Report it; never retry in a loop. While one switches a volume, deploys of the
  project and `shipd run`/`exec` of services mounting it refuse the same way.
- A changed plan (release, services, placement or window) or a declined or
  expired approval: run the command again for a fresh preview and approval.
- `DEPLOYMENT_NOT_CONFIGURED`: restore is not enabled for this project yet.
- A backup without a recorded point in time is never offered; choose another.

## Volume backups or dumps

Never assume a backup exists. Volumes leave the cell only where the cell has
a backup target; without one, nothing does. Before relying on a backup, run
`shipd backups list --volume <name> --non-interactive`: it counts only with
`protection: restorable`, `coverage: enrolled` and a recent
`last_completed_at_millis`. Otherwise tell the user the data is unprotected.

Volume backups are crash-consistent: a database comes back as after a power
loss, minus unflushed writes. A dump adds a consistent copy to download,
import elsewhere or keep apart from the volume.

Dumps go into an `x-managed: s3` bucket, which stays on the cell until Shipd
mirrors buckets off-cell. A plan without a bucket can dump to its own
`persistent` volume instead.

The dump cron reaches the database over the network and never mounts its
volume. Build its image from the database image plus a pinned `mc`:

```
FROM mysql:9.7
COPY --from=ghcr.io/the-codecave/minio-mc:RELEASE.2025-08-13T08-35-41Z@sha256:959dc23bc9e1b71d612973efe22f03f700fdee5dbcfbf02612f5c478cf47a01d /usr/bin/mc /usr/bin/mc
```

```yaml
services:
  dumps:
    x-managed: s3
  mysql-dump:
    x-schedule: "15 3 * * *"
    x-secret-env:
      MYSQL_PWD: mysql_root_password
      S3_ENDPOINT: dumps.endpoint
      S3_BUCKET: dumps.bucket
      AWS_ACCESS_KEY_ID: dumps.access_key_id
      AWS_SECRET_ACCESS_KEY: dumps.secret_access_key
```

Its base `command:` runs, under `bash -ec` and `set -o pipefail`:

```
printf '%s\n%s\n' "$$AWS_ACCESS_KEY_ID" "$$AWS_SECRET_ACCESS_KEY" | mc alias set dumps "$$S3_ENDPOINT" >/dev/null
mysqldump -h mysql -u root --single-transaction --quick --routines --events --triggers --databases shop | gzip > /tmp/d.sql.gz
mc cp --quiet /tmp/d.sql.gz "dumps/$$S3_BUCKET/mysql/$$(date -u +%Y%m%dT%H%M%SZ).sql.gz"
mc rm --quiet --recursive --force --older-than 14d "dumps/$$S3_BUCKET/mysql/"
```

`--single-transaction` is consistent for InnoDB tables only, and only if no
schema change runs during the dump: keep migrations away from its schedule.
Credentials come only from `x-secret-env`: never `-p<password>` or keys as
arguments; `mc` reads the keys from stdin.

Redis here is a cache: it needs no import, and its volume restore brings it
back. For a copy, build from `redis:8` and run `redis-cli -h redis --rdb
/tmp/d.rdb`. Loading that RDB anywhere means Redis stopped, the file as
`dump.rdb` in its data directory and AOF off for that first start (with AOF
on, Redis ignores the RDB), then `CONFIG SET appendonly yes`.

## Import a large dump

`shipd run -i` passes at most 1 MiB of stdin. For more, upload the file, then run
a `x-schedule: "manual"` importer built like the dump cron, with the same
bindings, whose command streams it into the database:

```
shipd s3 cp ./dump.sql.gz s3://imports/import/dump.sql.gz --non-interactive
shipd run import
```

with `mc cat "imports/$$S3_BUCKET/import/dump.sql.gz" | gunzip | mysql -h mysql
-u root shop`. Import into a running database only what the user asked for: it
overwrites the tables the dump contains. `OBJECT_ENDPOINT_UNAVAILABLE` on
`s3 cp`: object access is not enabled on this cell yet; tell the user.

# Verify a backup without restoring

Use this when the user asks whether a volume's backup actually restores. The
probe never touches the live volume and needs no approval.

```
shipd backups verify <volume> --non-interactive
shipd backups verify <volume> --backup <bk_id> --non-interactive
```

MCP `backups_verify` takes `volume` and an optional `backup_id`. Without one it
probes the volume's newest completed backup; list IDs with
`shipd backups list --volume <name> --non-interactive` (MCP `backups`).

The cell restores the backup into a scratch volume, counts its files and bytes
read-only, measures the restore time and removes the scratch volume on every
outcome. The answer is the probe's `op_id` and state; `started: false` means a
probe of the same volume and backup already runs. Repeating the same command
after a lost answer returns the same probe; it never starts a second one.

## Reading the result

The outcome appears later as `last_verified` on that volume in `backups list`
and `backups show`:

- `verified`: files, bytes and `restore_millis`, the measured restore time.
- `failed`: names the step that failed; report it, the backup may not restore.
- `cancelled`: a restore of the volume started; the probe gave way to it.
- `expired`: the probe outlived its deadline.

## Refusals

- `ADMISSION_LIMIT_EXCEEDED`: one probe runs per project and probes per day are
  bounded per project and per cell. Wait `retry_after_seconds`; never loop.
- `VOLUME_RESTORE_IN_PROGRESS`: a restore of the volume runs; try after it ends.
- `BACKUP_NOT_FOUND` or `BACKUP_INVENTORY_UNKNOWN`: as for `backups show`.
- `DEPLOYMENT_NOT_CONFIGURED`: probes are not enabled for this project's cell.

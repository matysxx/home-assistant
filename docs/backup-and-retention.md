# Backup and Retention

## Scope

This stack stores persistent Home Assistant state in:

- `dev-ops/storage/homeassistant/config`

The stack backup covers that runtime configuration directory and local private
environment files. It does not back up certificates mounted from the external
reverse-proxy certificate source.

## Commands

- `./dev-ops/backup` — create one full backup snapshot
- `./dev-ops/cleanup` — delete backup directories older than
  `BACKUP_RETENTION_DAYS`
- `./dev-ops/install-systemd-user-backup` — install and enable the
  `systemd --user` timer for automatic backups

## Output

Backups are written to:

- `dev-ops/storage/backup/full/YYYYMMDD-HHMMSS/`

Each directory contains:

- `homeassistant-config.tar.gz`
- `.env`
- `src.env` if `src/.env` exists
- `metadata.txt`

## Defaults

- retention: `BACKUP_RETENTION_DAYS=30`
- schedule: `BACKUP_ON_CALENDAR=*-*-* 03:30:00`

## Operational Notes

- the backup is created host-side from the bind-mounted runtime directory
- transient log files and `.ha_run.lock` are excluded
- restore should be performed only with Home Assistant stopped

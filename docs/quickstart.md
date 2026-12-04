# Quickstart

1. `cp .env.dist .env`
2. `cp src/.env.dist src/.env`
3. Review bind-mount paths and stack-level values in `.env`
4. Set instance-specific container naming in `.env`
5. `chmod 600 src/.env`
6. `./dev-ops/setup`
7. `./dev-ops/start`
8. Optional: install automatic backups with `./dev-ops/install-systemd-user-backup`
9. Access Home Assistant through the technical endpoint prepared for validation
   or through the final reverse-proxy endpoint after cutover

## Recommended Root `.env` Values

- `COMPOSE_PROJECT_NAME` — private runtime project name
- `HA_CONTAINER_NAME` — private runtime container name
- `BACKUP_RETENTION_DAYS=30`
- `BACKUP_SCHEDULE=03:30`

## Optional: Enable History

For an existing running instance without `default_config:`, `recorder:`, or
`history:`, run `bash dev-ops/enable-history <container-name>` after pulling
the repository revision. It keeps existing YAML intact, saves a private copy
of the file and validates the new configuration without printing private values.
Restart only that Home Assistant container after validation succeeds.

Open **History** and select a switch or sensor to verify that new data is
recorded. Detailed history is retained for 10 days; measurements previously
not recorded cannot be recovered. Check the SQLite database and backup size
after a week. Keep the database and configuration backup out of Git.

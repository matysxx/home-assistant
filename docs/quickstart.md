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

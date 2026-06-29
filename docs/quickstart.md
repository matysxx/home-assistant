# Quickstart

1. `cp .env.dist .env`
2. `cp src/.env.dist src/.env`
3. Review bind-mount paths in `.env`
4. `chmod 600 src/.env`
5. `./dev-ops/setup`
6. `./dev-ops/start`
7. Optional: install automatic backups with `./dev-ops/install-systemd-user-backup`
8. Access Home Assistant through the technical endpoint prepared for validation
   or through the final reverse-proxy endpoint after cutover

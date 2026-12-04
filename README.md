# Home Assistant Stack

This repository provides a generic, anonymized Home Assistant stack template.

## Goals

- migrate Home Assistant from the currently foreign-managed container to a
  first-party stack
- preserve the workflow `local -> GitHub -> server`
- keep the public repository anonymized and free of secrets
- keep the template reusable across multiple Home Assistant instances

## Naming

- local repository directory in this workspace: operator-specific working copy
- GitHub repository: `matysxx/home-assistant`
- server runtime directory: instance-specific, private, outside Git
- target container name: instance-specific, private, via `.env`

## Layout

- `.ai/` — agent workflow, project context, task templates
- `compose.yaml` — stack definition
- `.env.dist` — stack-level variables
- `src/.env.dist` — runtime secret template
- `dev-ops/` — local operational scripts
- `docs/` — operational runbooks

## Key Runbooks

- `docs/migration-plan.md` — overall phased migration
- `docs/parallel-start-plan.md` — first parallel bootstrap on the server
- `docs/private-runtime-migration-checklist.md` — private runtime copy checklist
- `docs/cutover-and-rollback.md` — address switch and rollback procedure
- `docs/backup-and-retention.md` — backup model, retention, and timer setup
- `docs/update.md` — safe upstream image update and rollback procedure
- `docs/quickstart.md` — initial setup and optional 10-day history

## Runtime Model

- Home Assistant runs on the upstream image `ghcr.io/home-assistant/home-assistant:stable`
- the current source runtime uses host networking rather than published ports
- persistent configuration is mounted at `/config`
- certificates are expected as a read-only mount at `/certs`
- production reverse proxy remains outside this repository and is switched only
  after the target instance is validated
- communication `reverse proxy -> Home Assistant` remains encrypted, so backend
  HTTPS stays enabled inside Home Assistant
- rootless Podman and `systemd --user` are the target runtime and autostart
  model
- generated host-local unit files such as `container-*.service` are operational
  artifacts and are intentionally not tracked in Git

## Delivery Flow

- prepare and validate changes locally
- keep public files sanitized
- commit intentionally and push to GitHub
- pull the same revision on the private server runtime path
- run stack-local `dev-ops/` rollout commands on the server
- avoid server-only drift unless GitHub rollout is blocked and explicitly
  approved

## Backup Model

- stack-level backup is host-side, not in a dedicated cron container
- `./dev-ops/backup` creates `dev-ops/storage/backup/full/YYYYMMDD-HHMMSS/`
- each backup contains:
  - `homeassistant-config.tar.gz` with `/config`
  - `.env`
  - `src.env` when `src/.env` exists
  - `metadata.txt`
- backup excludes transient runtime files:
  - `home-assistant.log*`
  - `.ha_run.lock`
- TLS certificates mounted from the separate reverse-proxy certificate source
  are not archived by this stack
- `./dev-ops/cleanup` removes backup directories older than
  `BACKUP_RETENTION_DAYS`
- `./dev-ops/install-systemd-user-backup` installs a `systemd --user` timer
  using `BACKUP_SCHEDULE`
- default retention is `30` days
- default daily schedule is `03:30`

## Current Status

- migration from the externally managed Home Assistant runtime is complete
- the repository now represents the active first-party stack template and
  rollout path
- documentation covers migration, cutover, rollback, backup, and repository
  hygiene
- private runtime state remains outside Git and is rolled out from the same
  public template repository

## Migration Constraints

- the current external Home Assistant container stays online until the new
  instance is fully verified
- address cutover happens only after the new instance is working correctly
- no private Home Assistant data may be published to GitHub
- repository content must remain anonymized by default

## Operational Commands

- `./dev-ops/setup`
- `./dev-ops/start`
- `./dev-ops/update`
- `./dev-ops/shutdown`
- `./dev-ops/reset-runtime`
- `./dev-ops/backup`
- `./dev-ops/cleanup`
- `./dev-ops/install-systemd-user-backup`

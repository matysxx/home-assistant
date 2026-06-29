# Migration Plan

This document describes a phased migration from an externally managed Home
Assistant container to a repository-managed stack built from this template.

## Migration Status

Current repository state:

- source inventory completed
- parallel bootstrap completed
- private runtime data migrated outside Git
- production cutover completed
- old runtime retained only as quarantined fallback data
- host-side backup and 30-day retention added after cutover

## Non-Negotiable Rules

- Do not disconnect the current Home Assistant before the new stack is fully
  operational.
- Do not change the production address mapping before validation is complete.
- Do not publish private runtime data, secrets, tokens, certificates, internal
  identifiers, or real backups to GitHub.
- Prefer `local -> GitHub -> server` for all stack changes.

## Migration Phases

### Phase 1 — Source Inventory

Collect from the current `ha_vitro` runtime:

- exact image and version
- bind mounts and data paths
- network, ports, and restart model
- timezone and environment variables
- Home Assistant config root contents and private artifact classes
- reverse proxy assumptions currently targeting the external container

Current source inventory captured on June 29, 2026:

- image: `ghcr.io/home-assistant/home-assistant:stable`
- runtime image label version: `2026.1.3`
- created: June 26, 2026
- networking: `host`
- mounts:
  - private Home Assistant config mounted to `/config`
  - private certificate bundle mounted read-only to `/certs`
- timezone: `Europe/Warsaw`
- current runtime is launched through Podman/systemd rather than a persistent
  in-repo stack
- backend TLS is active in Home Assistant and must remain active for
  `reverse-proxy -> Home Assistant` communication

Output of this phase:

- sanitized infrastructure notes in repository docs
- private migration checklist kept outside Git

### Phase 2 — Repository Hardening

Prepare the repository so that it can safely exist in public:

- keep only sanitized `.env.dist` and `src/.env.dist`
- keep operational scripts generic
- ignore runtime data, snapshots, exports, databases, logs, and live configs
- document which files are allowed in Git and which are strictly local/server-only

### Phase 3 — Parallel Runtime

Deploy a new Home Assistant instance from this template without touching the current Home Assistant:

- separate application path chosen per instance
- separate technical port or technical reverse-proxy route
- backend HTTPS preserved between reverse proxy and Home Assistant
- no production hostname cutover yet

Success condition:

- new instance boots independently and remains isolated from production traffic

### Phase 4 — Private Data Migration

Move runtime data outside Git:

- copy selected Home Assistant configuration into the new stack storage
- migrate only through local or server-side private paths
- keep public repo limited to templates and procedures

Success condition:

- new instance starts with migrated private runtime data

### Phase 5 — Validation

Validate the new stack before cutover:

- startup health and logs
- core entities and integrations
- automations and scripts
- reverse proxy compatibility
- backend TLS handshake and certificate path
- local and remote access behavior

Success condition:

- functional parity is good enough to replace the current runtime

### Phase 6 — Address Cutover

Switch existing address mapping only after explicit approval:

- update reverse proxy backend target
- keep rollback path to the previous container
- observe runtime after cutover

Success condition:

- users reach the new stack through the current production address

### Phase 7 — Old Runtime Retirement

Retire the current external container only after stabilization:

- keep rollback window
- stop old runtime after agreed observation period
- update final documentation and rollback notes

### Phase 8 — Backup And Retention

Protect the first-party runtime after cutover:

- add repository-managed backup scripts
- keep backup retention explicit in root `.env`
- install `systemd --user` scheduling on the server

Success condition:

- one manual backup is verified
- recurring backups are scheduled
- cleanup policy is active

## Repository vs Private Data

### Allowed in Git

- stack structure
- sanitized documentation
- generic `dev-ops/` scripts
- `.env.dist` and `src/.env.dist`
- example configuration fragments stripped of private values
- sanitized Home Assistant configuration templates without real addresses or cert paths

### Never in Git

- real `/config` contents
- `secrets.yaml`
- `.storage/`
- certificates and keys
- webhook URLs
- tokens and passwords
- full backups and runtime exports
- private IPs and local device identifiers

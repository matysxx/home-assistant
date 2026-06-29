# Technical Specification

This document describes the concrete stack and repository layout for the
generic Home Assistant stack template.

## Stack

- Runtime orchestration: shell scripts + Compose-compatible YAML
- Application: Home Assistant
- Reverse proxy: external HTTPS frontend outside this repository
- Persistence: bind-mounted configuration and runtime data

## Runtime and Delivery Model

- Primary runtime: rootless Podman on Debian
- Compatibility target: Docker Compose / Podman Compose
- Application image: upstream Home Assistant image unless later replaced by a
  custom build
- Networking: host network to stay aligned with the current runtime model
- Certificate access: read-only bind mount available at `/certs`
- Reverse-proxy upstream protocol: HTTPS between proxy and Home Assistant
- Background migrations and operational steps: handled through `dev-ops/`

## Repository Structure

```text
compose.yaml
compose.override.example.yaml
.env.dist
src/.env.dist
dev-ops/
  backup
  cleanup
  compose
  install-systemd-user-backup
  setup
  start
  update
  shutdown
  reset-runtime
  storage/
docs/
.ai/
```

## Testing and Quality Tooling

Common entries:
- `bash -n` for shell script syntax validation
- `podman compose config` for stack rendering
- controlled runtime verification on the Debian server through `dev-ops/`

## Constraints and Conventions

- image selection/version variables belong only to root `.env`
- `src/.env` is for runtime secrets and container environment values
- stack scripts must remain local to the checked-out template repository
- persistent data should be bind-mounted to `dev-ops/storage/*`
- public repository content must remain anonymized
- recurring backup scheduling is implemented through `systemd --user`, not a
  dedicated in-container cron service

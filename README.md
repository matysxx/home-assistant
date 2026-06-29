# vitrobud-ha

`vitrobud-ha` is the repository-managed Home Assistant stack for the
`Kontenery` workspace.

## Goals

- migrate Home Assistant from the currently foreign-managed container to a
  first-party stack
- preserve the workflow `local -> GitHub -> server`
- keep the public repository anonymized and free of secrets
- align repository structure with the existing Vitrobud container projects

## Naming

- local repository directory in this workspace: `vitrobud-ha`
- GitHub repository: `matysxx/home-assistant`
- server runtime directory: `homea-vitro`
- target container name: `vitrobud-ha`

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

## Runtime Model

- Home Assistant runs on the upstream image `ghcr.io/home-assistant/home-assistant:stable`
- the current source runtime uses host networking rather than published ports
- persistent configuration is mounted at `/config`
- certificates are expected as a read-only mount at `/certs`
- production reverse proxy remains outside this repository and is switched only
  after the new stack is validated
- communication `reverse proxy -> Home Assistant` remains encrypted, so backend
  HTTPS stays enabled inside Home Assistant

## Current Status

This repository is currently a scaffold for the migration effort. Runtime
details, data migration procedures, and the final rollout model are prepared in
subsequent steps.

## Migration Constraints

- the current external Home Assistant container stays online until the new
  stack is fully verified
- address cutover happens only after the new stack is working correctly
- no private Home Assistant data may be published to GitHub
- repository content must remain anonymized by default

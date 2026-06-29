# Parallel Start Plan

This runbook describes how to bootstrap `vitrobud-ha` on the server without
disconnecting the current external Home Assistant runtime.

## Objective

Bring up the new Home Assistant stack in parallel so that:

- the current `ha_vitro` remains online,
- the new stack has its own repository-managed path,
- backend HTTPS remains enabled,
- validation can happen before any production address cutover.

## Design Constraints

- The current source runtime uses `host` networking.
- The current source runtime serves HTTPS on port `8123`.
- A second Home Assistant instance cannot bind the same host port at the same time.

## Parallel Runtime Strategy

For the parallel phase, the new Home Assistant instance must:

- run with the same container image family,
- keep HTTPS enabled in Home Assistant,
- use a temporary parallel HTTPS port different from the current production port,
- remain reachable only through a technical validation path until cutover.

## Required Private Runtime Adjustments

These values must stay outside Git:

- temporary parallel backend port for the new Home Assistant instance,
- real certificate filenames under `/certs`,
- real `internal_url` and `external_url`,
- real trusted proxy addresses.

## Server-Side Directory Layout

Target application path:

- `/home/Kontenery/homea-vitro`

Expected private runtime storage:

- `/home/Kontenery/homea-vitro/dev-ops/storage/homeassistant/config`
- `/home/Kontenery/homea-vitro/dev-ops/storage/certs`

## First Bootstrap Sequence

1. Clone or pull the repository into `/home/Kontenery/homea-vitro`
2. Create `.env` from `.env.dist`
3. Create `src/.env` from `src/.env.dist`
4. Prepare storage directories with `./dev-ops/setup`
5. Copy private runtime data into `dev-ops/storage/homeassistant/config`
6. Make private certificates available in `dev-ops/storage/certs`
7. Adjust the private Home Assistant configuration for the temporary parallel port
8. Start the stack with `./dev-ops/start`
9. Verify logs and HTTPS reachability on the temporary backend endpoint

## Success Criteria

- current `ha_vitro` still serves production traffic,
- new `vitrobud-ha` starts successfully,
- reverse proxy can reach the new backend over HTTPS on the temporary port,
- migrated runtime state is consistent enough for validation.

## Failure Policy

If the new stack fails during bootstrap:

- do not touch the current `ha_vitro`,
- fix the new stack in isolation,
- repeat the parallel bootstrap until the new stack is stable.

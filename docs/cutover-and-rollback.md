# Cutover And Rollback

This runbook defines the final address switch and the immediate rollback path.

## Preconditions

Do not cut over until all are true:

- the new instance has been running in parallel,
- reverse proxy reaches the new backend over HTTPS,
- Home Assistant startup is clean enough for production use,
- core entities and integrations work,
- the operator explicitly approves the cutover.

## Cutover Goal

Keep the public address model unchanged while changing only the backend target
from the current external Home Assistant runtime to the new repository-managed
stack.

## Cutover Sequence

1. confirm the new backend is healthy
2. update reverse proxy backend target to the new Home Assistant backend
3. verify external reachability through the production address
4. verify login and basic dashboard load
5. verify at least one representative integration path
6. keep the old runtime intact during the observation window

## Rollback Trigger

Rollback immediately if:

- reverse proxy cannot complete backend HTTPS to the new stack,
- Home Assistant fails after cutover,
- core integrations or auth break,
- state corruption is suspected.

## Rollback Sequence

1. restore reverse proxy backend target to the old `ha_vitro`
2. verify production access through the old runtime
3. keep the new stack isolated for diagnosis
4. do not destroy the new runtime state until root cause is understood

## Retirement Window

The old `ha_vitro` should be retired only after:

- the new stack is stable for the agreed observation period,
- rollback is no longer needed,
- final documentation is updated.

If the old runtime is kept temporarily for safety, move its directory into a
clearly named quarantine path instead of deleting it immediately.

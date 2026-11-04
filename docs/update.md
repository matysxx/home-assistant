# Updating Home Assistant

## Scope

This runbook updates the upstream Home Assistant image without changing
instance-specific configuration, certificates, or persistent data.

## Delivery Flow

1. Validate the public template locally.
2. Commit and push only sanitized repository changes to GitHub.
3. On the server, pull the same Git revision into the private runtime path.
4. Run `./dev-ops/update` from that runtime path.
5. Confirm the container is healthy before treating the rollout as complete.

Do not edit private `.env`, `src/.env`, certificates, or data under
`dev-ops/storage/` as part of an image update.

## Preflight

On the server, from the private runtime directory:

```bash
git pull --ff-only
./dev-ops/backup
./dev-ops/compose ps
```

The backup must succeed before continuing. Confirm that the checked-out commit
matches the revision validated locally and pushed to GitHub.

## Update

```bash
./dev-ops/update
./dev-ops/compose ps
./dev-ops/compose logs --tail=100 homeassistant
```

`dev-ops/update` pulls the image selected by `HA_IMAGE` and recreates only the
Home Assistant service. With the default `stable` tag, it retrieves the current
stable upstream release. Persistent configuration remains in the bind-mounted
storage directory.

## Post-Update Checks

- Home Assistant responds through the existing reverse proxy.
- The container remains running after a short observation period.
- Integrations and automations load as expected.
- The backup timer remains enabled and the latest backup is present.
- No private runtime files appear in `git status`.

## Rollback

If the update fails, keep the runtime data unchanged. Restore service
availability by selecting the previously known-good immutable image reference
in the private root `.env`, then run:

```bash
./dev-ops/compose up -d
```

Treat the rollback image reference as private operational state unless it is
intended to become the generic template default. Do not publish instance data
or local image history to GitHub.

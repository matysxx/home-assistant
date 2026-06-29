# Environments

This file captures the practical environments used by the generic Home Assistant stack template.

## Environment Matrix

| Environment | Purpose | Access | App Path |
|-------------|---------|--------|----------|
| local | Repository editing and preparation on the workstation | direct filesystem access | local repo root |
| server-staging | Example Debian deployment used for integration work | SSH (configured by operator) | private instance path |

## Logs

| Environment | Application logs | System logs |
|-------------|-----------------|-------------|
| local | repository-local command output | local terminal output |
| server-staging | `./dev-ops/compose logs` | instance-specific systemd unit if used |

## Services

| Service | Purpose |
|---------|---------|
| `homeassistant` | Main Home Assistant runtime |

## Operational Notes

- Remote operations should be executed only after the exact SSH command is
  presented to the user and approved.
- Rollouts should target an instance-specific private path outside Git.
- Reverse proxy is managed outside this repository and should keep the current
  production mapping until validation is complete.
- Do not assume production and staging are separate unless the user explicitly
  defines an additional environment.

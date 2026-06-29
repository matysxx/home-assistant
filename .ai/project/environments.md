# Environments

This file captures the practical environments used by the generic Home Assistant stack template.

## Environment Matrix

| Environment | Purpose | Access | App Path |
|-------------|---------|--------|----------|
| local | Repository editing and preparation on the workstation | direct filesystem access | local repo root |
| server-runtime | Debian deployment used for the active first-party runtime | SSH (configured by operator) | private instance path |

## Logs

| Environment | Application logs | System logs |
|-------------|-----------------|-------------|
| local | repository-local command output | local terminal output |
| server-runtime | `./dev-ops/compose logs` | instance-specific `systemd --user` units and timers |

## Services

| Service | Purpose |
|---------|---------|
| `homeassistant` | Main Home Assistant runtime |

## Operational Components

| Component | Purpose |
|-----------|---------|
| `container` unit | start the Home Assistant container on login/boot with lingering |
| backup timer | run host-side backup and retention cleanup |

## Operational Notes

- Remote operations should be executed only after the exact SSH command is
  presented to the user and approved.
- Rollouts should target an instance-specific private path outside Git.
- Reverse proxy is managed outside this repository and should keep the current
  production mapping until validation is complete.
- Do not assume production and staging are separate unless the user explicitly
  defines an additional environment.
- The server runtime should stay aligned with the same Git revision that was
  validated locally and pushed to GitHub.

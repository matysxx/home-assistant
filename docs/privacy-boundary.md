# Privacy Boundary

This repository is public. Treat every tracked file as publishable.

## Public Layer

The public layer may include:

- repository structure
- generic compose definitions
- generic shell scripts
- sanitized examples
- operational documentation with anonymized values

## Private Layer

The private layer must stay outside Git:

- live Home Assistant configuration
- secrets and credentials
- `.storage/` internals
- local network details
- reverse proxy private endpoints
- backup archives and exports
- logs containing runtime identifiers

## Working Rule

If a file or value is ambiguous, treat it as private until it has been
explicitly sanitized.

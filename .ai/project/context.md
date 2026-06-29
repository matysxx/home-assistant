# Project Context

This document defines the working context for `vitrobud-ha`.

## Business Overview

`vitrobud-ha` packages a portable Home Assistant deployment used as one of the
service stacks in the broader `Kontenery` workspace. The repository is focused
on predictable operations, sanitized public Git history, and safe server rollout
for the Vitrobud environment.

Core themes:
- migration from an externally maintained container to a first-party stack,
- repository-driven operations and deployment hygiene,
- explicit separation between public scaffolding and private runtime data.

## Project Identifiers

- **Project key:** `VHA`
- **Main branch:** `main`
- **Repository:** GitHub — `matysxx/home-assistant`

## Knowledge Sources

Current systems in use:
- local files in `.ai/prd/` for task tracking
- repository documentation in `README.md` and `docs/`
- GitHub for code hosting and branch history

The repository itself is the primary source of truth for operational behavior.

## Collaboration Expectations

- Prefer repository-first changes: local repo, GitHub, then server rollout.
- Use `staging` as the active integration branch for server work unless the user
  explicitly directs otherwise.
- Use exact SSH commands and wait for user approval before executing remote
  operations on the Debian host.
- Treat server-side direct edits as exceptions, not the default workflow.

## Branch and Commit Conventions

- Stable baseline: `main`
- Active integration branch: `staging`
- Operational work may be rolled out from `staging`
- Commit format: Conventional Commits

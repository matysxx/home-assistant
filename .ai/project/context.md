# Project Context

This document defines the working context for the generic Home Assistant stack template.

## Business Overview

This repository packages a portable Home Assistant deployment template. The
repository is focused on predictable operations, sanitized public Git history,
and safe server rollout patterns for reusable Home Assistant instances.

Core themes:
- migration from an externally maintained container to a first-party stack,
- repository-driven operations and deployment hygiene,
- explicit separation between public scaffolding and private runtime data.

## Project Identifiers

- **Project key:** `HASTACK`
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
- Use `main` as the active rollout branch unless the user explicitly introduces
  another branch for integration work.
- Use exact SSH commands and wait for user approval before executing remote
  operations on the Debian host.
- Treat server-side direct edits as exceptions, not the default workflow.

## Branch and Commit Conventions

- Stable baseline: `main`
- Active rollout branch: `main`
- If a temporary integration branch is introduced later, document it here
  before using it for rollout
- Commit format: Conventional Commits

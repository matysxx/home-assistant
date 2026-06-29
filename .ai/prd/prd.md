# PRD — vitrobud-ha

This file is the lightweight product-level context for the Home Assistant stack.

## Purpose

- keep `vitrobud-ha` predictable as an operational container stack
- preserve repository-driven rollout: local -> GitHub -> server
- keep security-sensitive runtime data outside Git
- migrate away from the currently foreign-managed Home Assistant container

## Scope

- repository scaffold and runtime scripts under `dev-ops/`
- Home Assistant runtime configuration and persistence layout
- anonymized public repository content
- safe rollout and cutover procedures

## Source Of Truth

Use this hierarchy:

1. `README.md` for operational procedures and checklists
2. `.ai/project/context.md` for repository context and collaboration rules
3. `.ai/guidelines.md` for agent workflow and constraints
4. this `prd.md` for milestone-level decisions

## Current Milestones

- repository scaffold created from `ai-guidelines-mat`
- stack structure aligned to the `Kontenery` workspace conventions
- migration analysis and rollout plan pending

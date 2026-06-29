# PRD — Home Assistant Stack Template

This file is the lightweight product-level context for the generic Home Assistant stack template.

## Purpose

- keep this template predictable as an operational container stack
- preserve repository-driven rollout: local -> GitHub -> server
- keep security-sensitive runtime data outside Git
- keep the template suitable for migrating externally managed Home Assistant runtimes into first-party stacks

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
- migration inventory and rollout plan completed
- first-party runtime cutover completed
- backup retention model implemented with a 30-day host-side policy

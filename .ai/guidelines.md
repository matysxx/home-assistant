# Home Assistant Stack — AI Guidelines

Read these files first before making decisions:

1. `project/context.md` — repository identity, branch model, task tracking
2. `project/tech-spec.md` — stack, runtime model, repository layout
3. `project/environments.md` — local and server access patterns

## Project Type

This repository is a generic template for a Home Assistant container stack.

It is not a generic application repository. The primary deliverable is an
operational container stack with:
- repository-managed runtime configuration,
- stack-level dev-ops scripts,
- rootless Podman as the primary runtime,
- repository-driven rollout to the Debian host.

## Role Routing

Choose the minimal role flow needed for the task:

| Situation | Read first |
|-----------|------------|
| Bug, failed rollout, broken runtime, integration problem | `flows/bugfix.md` |
| Existing task continuation | `flows/task-continuation.md` |
| New requirement or design work | `flows/design-to-code.md` |
| Direct code or script implementation | `roles/coder/coder.md` |
| Runtime investigation, logs, reproduction | `roles/debugger/debugger.md` |
| Task/commit/PR hygiene | `roles/manager/manager.md` |

## Operating Rules

### Repository First

Preferred workflow:

1. change locally in the repository,
2. anonymize configuration before publishing,
3. commit intentionally,
4. push to GitHub,
5. pull on the target server,
6. run rollout scripts from the repository.

Do not edit server files directly unless GitHub-based rollout is blocked and the
user explicitly approves the exception.

### Server Safety

- Do not touch unrelated stacks.
- Do not restart Podman globally.
- For remote operations on the Debian server, show the exact SSH command first
  and wait for user approval before executing it.
- Prefer stack-local scripts from `dev-ops/` over raw container runtime
  commands, unless diagnosis requires lower-level inspection.

### Environment Ownership

- Root `.env` owns stack-level and image-level configuration.
- `src/.env` owns runtime secrets and container environment values.
- Do not duplicate image selection values across both files.

### Runtime Model

- The stack should stay compatible with rootless Podman.
- Persistent artifacts should use bind mounts under `dev-ops/storage/`.
- Public GitHub content must stay sanitized; secrets, tokens, precise local
  network identifiers, and private certificates must not be committed.

### Documentation Discipline

When behavior changes, update the relevant repository documentation:
- `README.md`
- `docs/quickstart.md`
- `.ai/project/*.md` when the change affects process, environments, or stack
  structure

## Task Tracking

Task metadata for this repository lives in `.ai/prd/`:
- `prd.md` — committed lightweight product context and milestone log
- `task-status.local.md` — local-only scratch state for active work

## Local Task Wiki

- `wiki/tasks/**` is local-only operational memory and must not be committed.
- Before ending any task, agents must update the local task wiki even if the user does not explicitly ask for it.
- Mandatory final context dump targets:
  - `wiki/tasks/{TASK_KEY}/summary.md`
  - `wiki/tasks/{TASK_KEY}/heartbeat.md`
  - `wiki/tasks/{TASK_KEY}/handoff.md`
  - `wiki/tasks/{TASK_KEY}/observations.md`

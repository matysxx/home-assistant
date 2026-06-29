# Private Runtime Migration Checklist

This checklist covers runtime data that must be migrated privately and must not
be committed to GitHub.

## Never Commit

- `/config/configuration.yaml`
- `/config/.storage/*`
- `/config/home-assistant.log*`
- `/config/.shopping_list.json`
- any generated runtime lock files
- real certificate files
- any backup or export archives

## Migrate Privately

### Required

- `configuration.yaml`
- `.storage/`

### Usually Keep

- `blueprints/`
- `deps/`
- `tts/`

### Usually Exclude From Git And Review Before Copy

- `home-assistant.log`
- `home-assistant.log.1`
- `home-assistant.log.fault`
- `.ha_run.lock`

## Validation Focus After Copy

- Home Assistant starts without storage migration errors
- entity registry loads correctly
- auth and onboarding state remain valid
- exposed entities and HomeKit state load without corruption
- HTTP integration still uses backend HTTPS

## Private Configuration Decisions

Before first parallel start, update private runtime values:

- temporary parallel HTTPS port
- real `internal_url`
- real `external_url`
- real certificate filenames
- trusted proxy IP list

## Recommended Copy Order

1. stop only the new target stack if it exists
2. copy `configuration.yaml`
3. copy `.storage/`
4. copy `blueprints/`
5. copy `deps/` only if needed
6. copy `tts/` only if needed
7. leave logs behind unless needed for diagnosis

## Acceptance Criteria

- the new stack starts from the copied runtime state
- no private runtime files are added to Git
- the old `ha_vitro` remains untouched during migration

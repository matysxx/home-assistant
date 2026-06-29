# SSH Approval Commands

This file is the staging area for the exact SSH commands that will need user
approval before remote execution.

## Planned Command Groups

### 1. Server Path Bootstrap

Purpose:

- prepare the chosen private instance path
- clone or update the repository on the server

### 2. Private Runtime Copy

Purpose:

- prepare target storage directories
- copy private runtime data into the new stack path

### 3. Parallel Start

Purpose:

- create `.env` and `src/.env`
- start the new stack without touching the old one

### 4. Validation

Purpose:

- inspect logs
- verify the new backend HTTPS endpoint

### 5. Cutover

Purpose:

- switch reverse proxy backend target after explicit approval

### 6. Post-Cutover Hygiene

Purpose:

- verify `systemd --user` units
- quarantine old runtime paths instead of deleting them
- remove obsolete runtime references after approval

### 7. Backup Rollout

Purpose:

- pull repository updates on the server
- install or refresh the `systemd --user` backup timer
- run a first manual backup verification

## Rule

None of these commands should be executed until they are shown exactly and the
user approves them.

Start a new development session by creating a session file in `sessions/` with the format `YYYY-MM-DD-HHMM-$ARGUMENTS.md` (or just `YYYY-MM-DD-HHMM.md` if no name provided).

Before creating the file, run `git rev-parse HEAD` and capture the output as the baseline commit hash.

The session file should contain the following sections in order:

1. Title: Session name and timestamp (e.g. `# Session: refactor-auth — 2025-06-16 14:30`)
2. Metadata block immediately below the title:
   ```
   **Started:** YYYY-MM-DD HH:MM
   **Baseline commit:** <hash from git rev-parse HEAD>
   ```
3. `## Goals` section — leave it empty. The user will populate it themselves.
4. `## TODO` section — leave it empty. Use standard markdown checkboxes when items are added:
   ```
   ## TODO
   - [ ] Task not yet done
   - [x] Task already completed
   ```
5. `## Progress` section — leave it empty, ready for updates.

After creating the file, create or update `sessions/.current-session` to contain the active session filename.

Confirm the session has started and remind the user they can:
- Update it with `/project:session-update`
- End it with `/project:session-end`

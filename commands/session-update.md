Update the current development session by:

1. Check if `sessions/.current-session` exists to find the active session
2. If no active session, inform user to start one with `/project:session-start`
3. Read the session file. Find the **Last commit** hash from the most recent update block. If no previous update exists, use the **Baseline commit** hash from the session metadata. Call this `<last-commit>`.
4. Run two git commands:
   - `git status --porcelain` — captures the current working tree state (added/modified/deleted files)
   - `git log --oneline <last-commit>..HEAD` — captures all commits since the last update (or since session start)
5. Determine the update summary:
   - If $ARGUMENTS is provided, use it as the summary text.
   - If $ARGUMENTS is empty, use the output of `git log --oneline <last-commit>..HEAD` as the summary (one line per commit).
6. Read the `## TODO` section of the session file. Check off any items that were completed during this update. If the user mentioned new tasks in $ARGUMENTS, add them as unchecked items.
7. Run `git rev-parse HEAD` to get the current commit hash.
8. Append an update block to the `## Progress` section with the following format:

```
### Update - YYYY-MM-DD HH:MM

**Summary**: [update text from step 5]

**Commits since last update**:
[output of git log --oneline <last-commit>..HEAD, or "(none)" if empty]

**Git Status**:
[output of git status --porcelain, or "(clean)" if empty]

**Last commit:** <hash from git rev-parse HEAD>
```

Keep updates concise but comprehensive for future reference.

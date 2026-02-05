End the current development session by:

1. Check `sessions/.current-session` for the active session
2. If no active session, inform user there's nothing to end
3. Read the session file. Extract the **Baseline commit** hash from the session metadata.
4. Run `git log --oneline <baseline>..HEAD` to get the exact list of all commits made during the session. The line count is the commit count.
5. Run `git status --porcelain` for the final working tree state.
6. Read the `## TODO` section: lines matching `- [x]` are completed tasks, lines matching `- [ ]` are remaining tasks. Count each.
7. Append a comprehensive end-of-session summary including:
   - Session duration (compute from the start time in the metadata)
   - Git summary:
     * Output of `git log --oneline <baseline>..HEAD` (the full commit list and count)
     * Total files changed (added/modified/deleted) across the session
     * Final git status (from step 5)
   - Todo summary:
     * Total tasks completed (count of `- [x]` lines) / remaining (count of `- [ ]` lines)
     * List all completed tasks
     * List any incomplete tasks
   - Key accomplishments
   - All features implemented
   - Problems encountered and solutions
   - Breaking changes or important findings
   - Dependencies added/removed
   - Configuration changes
   - Deployment steps taken
   - Lessons learned
   - What wasn't completed
   - Tips for future developers

8. Empty the `sessions/.current-session` file (don't remove it, just clear its contents)
9. Inform user the session has been documented

The summary should be thorough enough that another developer (or AI) can understand everything that happened without reading the entire session.

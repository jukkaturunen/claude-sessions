Show the current session status by:

1. Check if `sessions/.current-session` exists
2. If no active session, inform user and suggest starting one
3. If active session exists:
   - Show session name and filename
   - Parse the start time from the session filename (format `YYYY-MM-DD-HHMM`) and compute the duration by subtracting it from the current time. Display as e.g. "2h 34m".
   - Show the most recent update block from `## Progress` (or note that no updates have been made yet)
   - Read and display the `## TODO` section to show current task status (checked vs unchecked items)
   - Remind user of available commands

Keep the output concise and informative.

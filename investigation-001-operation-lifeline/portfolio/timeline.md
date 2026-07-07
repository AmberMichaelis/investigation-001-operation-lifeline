# Investigation Timeline

| Time (UTC) | Event ID | Description |
|------------|----------|-------------|
| 12:10:36   | 4624     | Successful RDP logon by socadmin |
| 12:14:10   | 4688     | powershell.exe launched |
| 12:21:10   | 4688     | schtasks.exe executed |
| 12:21:30   | 4698     | Scheduled task created |
| 12:22:00   | 4688     | Scheduled task executed |
| 12:22:00   | 4688     | notepad.exe launched |

## Summary

The investigation identified a successful remote logon followed by PowerShell activity, scheduled task creation, and task execution. Correlation of authentication events and process creation events allowed reconstruction of the activity timeline.

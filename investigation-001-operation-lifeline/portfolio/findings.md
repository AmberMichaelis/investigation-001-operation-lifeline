# Findings

## Finding 1: Successful Authentication

Event ID 4624 identified a successful RDP logon to the Windows Server VM using the socadmin account.

Evidence:
- Successful logon events (4624)
- RDP session established

---

## Finding 2: PowerShell Execution

Event ID 4688 showed PowerShell being launched by the authenticated user.

Evidence:
- powershell.exe process creation
- Parent process relationship identified

---

## Finding 3: Scheduled Task Creation

Event IDs 4698 and 4702 identified the creation and modification of a scheduled task named LifelineTask.

Evidence:
- schtasks.exe execution
- Scheduled task creation events

---

## Finding 4: Task Execution

Subsequent process creation events showed execution of the scheduled task and launch of notepad.exe.

Evidence:
- schtasks.exe execution
- notepad.exe process creation

---

## Conclusion

Collected telemetry was sufficient to reconstruct the sequence of user actions from authentication through scheduled task execution.

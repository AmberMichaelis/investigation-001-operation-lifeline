<!-- @format -->

# Operation Lifeline Lab Steps

1. Create Azure account
2. Create budget alert: $10 budget, email alerts at 50% and 80%
3. Create resource group: RG-Operation-Lifeline
4. Create log analytics workspace: law-operation-lifeline
5. Add Microsoft Sentinel to law-operation-lifeline
6. Create VM, Windows Server 2022 Datacenter Azure Edition, Standard B2ts v2 (2 vcpus, 1 GiB memory): lifeline-vm
7. Enable auto-shutdown
8. Connect Windows Security Events via AMA
9. Create Data Collection Rule: DCR-Operation-Lifeline
10. Verify heartbeat query in Log Analytics

## Resource Group Structure

Resource Group
 ├─ VM
 ├─ Log Analytics Workspace
 ├─ Data Collection Rule
 └─ Sentinel

## Lab Architecture

Resource Group
↓
Log Analytics Workspace
↓
Microsoft Sentinel
↓
Virtual Machine
↓
Data Connectors
↓
Investigation

## VM Architecture

Virtual Machine
↓
Connect to Log Analytics
↓
Connect to Sentinel
↓
Generate Events
↓
Investigate with KQL
↓
Build Operation Lifeline

# Operation Lifeline Timeline

## Known Lab Actions

- VM: lifeline-vm
- Account used: socadmin
- Activity generated:
  - RDP login
  - PowerShell commands
  - Created C:\Lifeline
  - Created notes.txt
  - Created credentials.txt with fake data
  - Created scheduled task: LifelineTask

  ## Evidence Timeline

| Time UTC | Event ID | Event Type | Account | Evidence |
|---|---:|---|---|---|
| 2026-07-05 HH:MM | 4624 | Successful logon | socadmin | RDP session established |
| 2026-07-05 HH:MM | 4688 | Process created | socadmin | powershell.exe launched |
| 2026-07-05 HH:MM | 4688 | Process created | socadmin | schtasks.exe created LifelineTask |
| 2026-07-05 HH:MM | 4698/4702 | Scheduled task activity | socadmin | LifelineTask configured to run notepad.exe |
| 2026-07-05 HH:MM | 4688 | Process created | socadmin | notepad.exe launched |


# Investigation Timeline

## Initial Access

12:10:36 UTC
Event ID: 4624
User: socadmin
Source IP: 50.52.60.97

Successful RDP logon to lifeline-vm.

---

## Interactive Activity

12:14:10 UTC
Event ID: 4688

powershell.exe launched by socadmin.

---

## Persistence Activity

12:21:10 UTC
Event ID: 4688

schtasks.exe executed from PowerShell.

12:21:30 UTC
Event ID: 4698

Scheduled task created.

---

## Task Execution

12:22:00 UTC
Event ID: 4688

schtasks.exe executed.

12:22:00 UTC
Event ID: 4688

notepad.exe launched by scheduled task.

---

## Notes

During the investigation, the analyst identified a successful RDP logon, subsequent PowerShell execution, creation of a scheduled task, and execution of that task. Correlation of Event IDs 4624, 4688, 4698, and 4702 allowed reconstruction of the activity timeline.

# Executive Summary

Operation Lifeline is a Microsoft Sentinel investigation performed in a controlled Azure environment.

A Windows Server 2022 virtual machine was onboarded into Microsoft Sentinel using Azure Monitor Agent and a Data Collection Rule. Telemetry was successfully ingested into a Log Analytics Workspace and analyzed using Kusto Query Language (KQL).

The investigation focused on identifying and reconstructing user activity including:

- Successful logons
- Process creation events
- PowerShell execution
- Scheduled task creation
- Scheduled task execution

By correlating Windows Security Event logs, a complete timeline of activity was reconstructed.

## Technologies Used

- Microsoft Azure
- Microsoft Sentinel
- Log Analytics Workspace
- Azure Monitor Agent
- Windows Server 2022
- Kusto Query Language (KQL)

## Outcome

The investigation successfully demonstrated end-to-end collection, analysis, and reconstruction of Windows security events within Microsoft Sentinel.

<!-- @format -->

# Architecture

## Environment

Operation Lifeline was conducted in a Microsoft Azure environment using the following components:

- Microsoft Sentinel
- Log Analytics Workspace
- Azure Monitor Agent (AMA)
- Data Collection Rule (DCR)
- Windows Server 2022 Virtual Machine

## Data Flow

Windows Server 2022 VM

↓

Azure Monitor Agent

↓

Data Collection Rule

↓

Log Analytics Workspace

↓

Microsoft Sentinel

## Objective

Generate Windows Security Events and investigate them using KQL using Microsoft Sentinel.

## Skills Demonstrated

- Azure Administration
- Microsoft Sentinel
- Log Analytics
- Azure Monitor Agent
- Data Collection Rules
- KQL
- Windows Event Analysis
- Timeline Reconstruction

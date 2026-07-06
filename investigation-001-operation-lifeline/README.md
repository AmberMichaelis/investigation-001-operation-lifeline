# Investigation 001: Operation Lifeline

> Season 1: Apprentice Investigator
> Investigations Library
> Difficulty: Beginner

## Overview

Operation Lifeline is a scenario-based cybersecurity investigation built using Microsoft Azure and Microsoft Sentinel.

The investigation combines a real cloud environment with a fictional critical infrastructure scenario. The learner assumes the role of an independent cybersecurity investigator tasked with analyzing suspicious authentication activity against a cloud-hosted monitoring server.

Unlike a traditional lab that focuses on completing technical steps, Operation Lifeline emphasizes evidence collection, analysis, threat assessment, and professional reporting.

The technical environment is real.

The security telemetry is real.

The investigative process is real.

The story provides context.

---

## Scenario

In 2127, an international aid organization launches a modernization project supporting water infrastructure in northern Kenya.

The project includes:

* Water treatment systems
* Solar power infrastructure
* Internet connectivity
* Remote monitoring capabilities

Three days after deployment, the monitoring server begins experiencing unusual authentication activity.

Thousands of failed login attempts appear in the logs.

The organization lacks an internal security team and requests an independent investigation.

Your assignment is to determine:

* What activity is occurring?
* Is the server being targeted?
* Has a compromise occurred?
* What risks currently exist?
* What actions should be recommended?

---

## Learning Objectives

This investigation was designed to develop foundational skills in:

### Cloud Infrastructure

* Microsoft Azure
* Resource Groups
* Virtual Machines
* Public IP Addresses
* Network Security Groups

### Security Monitoring

* Windows Security Events
* Log Collection
* Security Telemetry
* Monitoring Workflows

### SIEM Operations

* Microsoft Sentinel
* Log Analytics Workspace
* Alert Investigation
* Incident Analysis

### Threat Detection

* Authentication Analysis
* Brute Force Detection
* Password Spraying Identification
* Source IP Investigation

### Investigation Skills

* Evidence Collection
* Timeline Reconstruction
* Threat Assessment
* Incident Reporting

---

## Environment Architecture

```text
Internet
    │
    ▼
Azure Virtual Machine
    │
    ▼
Windows Event Logs
    │
    ▼
Log Analytics Workspace
    │
    ▼
Microsoft Sentinel
    │
    ▼
Investigator
```

All investigative evidence originates from telemetry generated within the monitored Windows system.

---

## Technologies Used

| Category         | Technology                 |
| ---------------- | -------------------------- |
| Cloud Platform   | Microsoft Azure            |
| Operating System | Windows Server 2022        |
| SIEM             | Microsoft Sentinel         |
| Log Storage      | Log Analytics Workspace    |
| Query Language   | Kusto Query Language (KQL) |
| Framework        | MITRE ATT&CK               |
| Documentation    | Markdown & PDF Reports     |

---

## Investigation Missions

### Mission 1: Arrival

Objectives:

* Access Azure environment
* Review deployed resources
* Verify Sentinel configuration
* Confirm log ingestion

Skills:

* Azure navigation
* Resource Groups
* Virtual Machines
* Sentinel basics

---

### Mission 2: First Contact

Objectives:

* Review authentication logs
* Identify failed logins
* Determine affected accounts
* Analyze activity volume

Skills:

* Event ID 4625
* Authentication analysis
* KQL fundamentals

---

### Mission 3: Following the Evidence

Objectives:

* Investigate source IPs
* Analyze attack patterns
* Identify potential brute-force behavior

Skills:

* Threat detection
* IP analysis
* Log correlation

---

### Mission 4: The Successful Login

Objectives:

* Locate successful logins
* Evaluate legitimacy
* Compare successful and failed activity

Skills:

* Event ID 4624
* Context evaluation
* User activity analysis

---

### Mission 5: Building the Timeline

Objectives:

* Reconstruct events
* Correlate evidence
* Establish chronology

Skills:

* Timeline creation
* Evidence correlation

---

### Mission 6: Threat Assessment

Objectives:

* Assess risk
* Evaluate impact
* Develop recommendations

Skills:

* Risk analysis
* Security assessment

---

### Mission 7: Final Report

Objectives:

* Document findings
* Present evidence
* Deliver recommendations

Skills:

* Incident reporting
* Executive communication

---

## Repository Structure

```text
Investigations/
│
├── README.md
|
├── research/
|   |
│   ├── 001-operation-lifeline/
|     ├── screenshots/
|     ├── kql/
|     │   ├── successful-logons.kql
|     │   ├── failed-logons.kql
|     │   ├── process-creation.kql
|     │   ├── scheduled-task-activity.kql
|     │   ├── powershell-and-task-processes.kql
|     │   ├── account-timeline.kql
|     │   └── eventid-summary.kql
|     ├── timeline.md
|     └── final-report.md
│
├── investigation-001-Operation-Lifeline/
│   │
│   ├── README.md
│   │
│   ├── learner-version/
│   │   ├── docs/
│   │   │   ├── investigation-overview.md
│   │   │   ├── mission-1-arrival.md
│   │   │   ├── mission-2-first-contact.md
│   │   │   ├── mission-3-following-the-evidence.md
│   │   │   ├── mission-4-successful-login.md
│   │   │   ├── mission-5-building-the-timeline.md
│   │   │   ├── mission-6-threat-assessment.md
│   │   │   └── mission-7-final-report.md
│   │   │
│   │   ├── templates/
│   │   │   ├── investigation-notes-template.md
│   │   │   ├── evidence-log-template.md
│   │   │   ├── timeline-template.md
│   │   │   └── incident-report-template.md
│   │   │
│   │   └── hints/
│   │       ├── mission-1-hints.md
│   │       ├── mission-2-hints.md
│   │       └── mission-3-hints.md
│   │
│   ├── completed-version/
│   │   ├── mission-notes/
│   │   │   ├── mission-1-arrival.md
│   │   │   ├── mission-2-first-contact.md
│   │   │   ├── mission-3-following-the-evidence.md
│   │   │   ├── mission-4-successful-login.md
│   │   │   ├── mission-5-building-the-timeline.md
│   │   │   ├── mission-6-threat-assessment.md
│   │   │   └── mission-7-final-report.md
│   │   │
│   │   ├── kql/
│   │   │   ├── failed-logins.kql
│   │   │   ├── successful-logins.kql
│   │   │   ├── source-ip-analysis.kql
│   │   │   └── timeline-analysis.kql
│   │   │
│   │   ├── screenshots/
│   │   │   ├── azure-environment.png
│   │   │   ├── sentinel-dashboard.png
│   │   │   ├── failed-logins.png
│   │   │   └── investigation-timeline.png
│   │   │
│   │   ├── timeline.md
│   │   ├── lessons-learned.md
│   │   └── report/
│   │       └── final-incident-report.pdf
│   │
│   └── website-assets/
│       ├── images/
│       ├── dashboards/
│       └── downloadable-templates/
│
├── Investigation-002-Operation-Silent-Current/
├── Investigation-003-Operation-Ghost-User/
├── Investigation-004-Operation-Blackout/
│
└── Historical-Investigations/
    ├── Stuxnet/
    ├── SolarWinds/
    ├── Colonial-Pipeline/
    └── Target/
```

---

## MITRE ATT&CK Mapping

Observed behaviors may align with:

| Technique | Description       |
| --------- | ----------------- |
| T1110     | Brute Force       |
| T1078     | Valid Accounts    |
| TA0006    | Credential Access |
| TA0001    | Initial Access    |

---

## Key Findings

The investigation demonstrates several important concepts:

* Internet-facing systems are routinely targeted.
* Failed login activity is common.
* Suspicious activity does not automatically indicate compromise.
* Evidence must be correlated across multiple sources.
* Context is critical when interpreting security events.
* Effective security monitoring improves visibility and response.

---

## Skills Demonstrated

This project demonstrates experience with:

* Microsoft Azure
* Microsoft Sentinel
* Log Analytics Workspace
* Windows Security Events
* Kusto Query Language (KQL)
* Threat Detection
* Authentication Analysis
* Risk Assessment
* Incident Reporting
* MITRE ATT&CK
* Investigative Methodology

---

## Lessons Learned

One of the most important lessons from this investigation is that cybersecurity investigations are not about proving a theory.

They are about discovering what actually happened.

Professional investigators follow evidence, evaluate competing explanations, and communicate findings honestly—even when uncertainty remains.

---

## Future Investigations

Operation Lifeline serves as the first investigation within the Investigations Library project.

Future investigations will explore:

* Ransomware incidents
* Insider threats
* Phishing campaigns
* Threat hunting
* Industrial Control Systems (ICS)
* Operational Technology (OT)
* Historical cybersecurity cases
* Critical infrastructure protection

---

## Author

Amber Michaelis

B.S. Chemical Engineering
B.S. Computer Science
CompTIA Security+
Georgia Tech OMS Cybersecurity

Building investigative thinking through hands-on cybersecurity investigations.

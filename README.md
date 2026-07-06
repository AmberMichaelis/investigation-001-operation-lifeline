# Cybersecurity Investigations Library

A collection of hands-on cybersecurity investigations designed to develop technical skills, investigative thinking, threat analysis, and incident response capabilities through realistic scenarios and historical case studies.

---

## About This Project

The Investigations Library is a long-term learning and portfolio project focused on developing practical cybersecurity investigation skills.

Each investigation combines:

* Technical analysis
* Evidence collection
* Threat assessment
* Documentation
* Incident reporting
* Investigative reasoning

Investigations range from beginner cloud security exercises to advanced analyses of real-world cyber incidents and critical infrastructure attacks.

Every investigation follows a structured methodology:

```text
Observation
    ↓
Evidence
    ↓
Analysis
    ↓
Conclusion
```

---

## Investigation Categories

### Season 1 — Apprentice Investigator

Foundational investigations designed to teach core investigative skills.

| Investigation            | Focus Area                               | Status      |
| ------------------------ | ---------------------------------------- | ----------- |
| Operation Lifeline       | Azure, Sentinel, Authentication Analysis | In Progress |
| Operation Silent Current | Network Traffic Investigation            | Planned     |
| Operation Ghost User     | Identity and Account Investigation       | Planned     |
| Operation Blackout       | Incident Response Fundamentals           | Planned     |

Skills developed:

* Microsoft Azure
* Microsoft Sentinel
* KQL
* Log Analysis
* Authentication Analysis
* Security Monitoring
* Incident Reporting

---

### Season 2 — Critical Infrastructure

Investigations focused on operational technology, industrial systems, and critical infrastructure environments.

| Investigation            | Focus Area                    | Status  |
| ------------------------ | ----------------------------- | ------- |
| Operation Gridlock       | Electrical Grid Security      | Planned |
| Operation Pressure Point | Industrial Control Systems    | Planned |
| Operation Deepwater      | Water Infrastructure Security | Planned |
| Operation Ironworks      | Manufacturing Security        | Planned |

Skills developed:

* ICS Security
* OT Security
* SCADA Systems
* Critical Infrastructure Defense
* Risk Assessment

---

### Season 3 — International Security

Investigations involving nation-state activity, geopolitical conflict, intelligence operations, and cyber warfare.

| Investigation             | Focus Area                         | Status  |
| ------------------------- | ---------------------------------- | ------- |
| Operation Shadow Network  | State-Sponsored Activity           | Planned |
| Operation Northern Lights | Strategic Infrastructure Targeting | Planned |
| Operation False Flag      | Influence Operations               | Planned |
| Operation Silent Frontier | International Cyber Conflict       | Planned |

Skills developed:

* Threat Intelligence
* Attribution Analysis
* Information Warfare
* Geopolitical Risk Assessment
* Intelligence Methodology

---

### Season 4 — Historical Investigations

Investigations based on significant real-world cybersecurity incidents.

| Investigation     | Focus Area               | Status  |
| ----------------- | ------------------------ | ------- |
| Stuxnet           | Industrial Sabotage      | Planned |
| SolarWinds        | Supply Chain Compromise  | Planned |
| Colonial Pipeline | Ransomware Operations    | Planned |
| Target Breach     | Enterprise Intrusion     | Planned |
| Equifax Breach    | Vulnerability Management | Planned |
| NotPetya          | Destructive Malware      | Planned |

Skills developed:

* Incident Reconstruction
* Attack Chain Analysis
* Defensive Lessons Learned
* Threat Actor Methodology

---

### Season 5 — Special Investigations

Advanced investigations covering emerging technologies and unique cybersecurity challenges.

| Investigation          | Focus Area               | Status  |
| ---------------------- | ------------------------ | ------- |
| AI Log Investigator    | AI-Assisted Analysis     | Planned |
| Operation Deepfake     | Synthetic Media Analysis | Planned |
| Operation Echo Chamber | Information Operations   | Planned |
| Operation Dark Harbor  | Open-Source Intelligence | Planned |

Skills developed:

* OSINT
* AI Security
* Digital Forensics
* Emerging Threat Analysis

---

## Investigation Methodology

Each investigation follows a consistent process:

### 1. Background

Understanding the environment, stakeholders, and scenario.

### 2. Evidence Collection

Gathering logs, alerts, artifacts, and supporting information.

### 3. Analysis

Evaluating evidence and identifying relevant findings.

### 4. Timeline Construction

Reconstructing events in chronological order.

### 5. Risk Assessment

Determining potential impact and organizational risk.

### 6. Reporting

Producing clear, evidence-based conclusions and recommendations.

---

## Core Principles

### Follow the Evidence

Conclusions should be supported by evidence rather than assumptions.

### Correlate Information

Individual observations rarely tell the whole story.

### Consider Alternative Explanations

Investigators should actively test competing hypotheses.

### Accept Uncertainty

Not every question can be answered with complete certainty.

---

## Technologies Used

Investigations may include:

* Microsoft Azure
* Microsoft Sentinel
* Log Analytics Workspace
* Windows Event Logs
* Linux Logs
* KQL
* Wireshark
* Zeek
* Suricata
* Splunk
* Elastic
* Python
* PowerShell
* MITRE ATT&CK Framework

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
│       ├── screenshots/
│       ├── kql/
│       ├── notes/
│       ├── architecture/
│       ├── findings/
│       └── final-report/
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

## Long-Term Goal

The Investigations Library is intended to become a growing collection of practical cybersecurity investigations that demonstrate:

* Technical competency
* Investigative methodology
* Security analysis
* Threat detection
* Incident response
* Professional documentation

---

**Author:** Amber Michaelis
**Website:** [https://www.ambermichaelis.com](https://www.ambermichaelis.com)
**Project Status:** Active Development

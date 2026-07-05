# Mission 1: Arrival

**Investigation:** Investigation 001 — Operation Lifeline  
**Mission Number:** 1  
**Mission Title:** Arrival  
**Difficulty:** Beginner  
**Status:** Not Started

---

## Mission Briefing

Welcome, Investigator.

You have been assigned to assist with a cybersecurity assessment involving the East Africa Development Initiative, an international aid project operating in northern Kenya.

The initiative recently deployed a cloud-connected monitoring system used to support critical infrastructure serving several communities, including:

- Water treatment facilities
- Schools
- Medical clinics
- An orphanage

The monitoring environment was designed to allow engineers and administrators to remotely manage and observe operational systems from multiple locations.

Three weeks after deployment, administrators began noticing unusual authentication activity originating from external sources.

At this stage, no compromise has been confirmed.

Your assignment is to establish access to the investigation environment, document the infrastructure, and prepare for evidence collection.

This mission focuses on understanding the environment before drawing any conclusions.

---

## Mission Objectives

Complete the following tasks:

### Objective 1 — Create the Investigation Environment

Build the cloud environment that will serve as the investigation target.

Components should include:

- Azure Resource Group
- Windows Virtual Machine
- Public IP Address
- Network Security Group
- Log Analytics Workspace
- Microsoft Sentinel

---

### Objective 2 — Document the Environment

Record the details of all deployed resources.

Document:

- Resource names
- Resource types
- Regions
- Operating system
- Public IP address
- Security controls
- Connected services

---

### Objective 3 — Establish Investigator Access

Verify that the investigator workstation can successfully access the environment.

Confirm:

- Azure Portal access
- Virtual Machine access
- Log Analytics access
- Sentinel access

---

### Objective 4 — Create Baseline Documentation

Before investigating any activity, establish a baseline understanding of the environment.

Document:

- What systems exist
- What each system does
- How information flows through the environment
- What evidence sources may become available

---

## Why This Mission Matters

Many inexperienced analysts immediately begin searching for attackers.

Experienced investigators begin by understanding the environment.

Without context:

- Normal activity may appear suspicious.
- Suspicious activity may appear normal.
- Important evidence may be overlooked.

Before answering:

> What happened?

An investigator must first understand:

> What is supposed to happen?

---

## Environment Architecture

The expected architecture should resemble:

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

Additional components may be added during future missions.

---

## Investigation Notes

Use this section as a field notebook while completing the mission.

### Resource Group

Name:

```
Pending
```

Region:

```
Pending
```

Notes:

```
Pending
```

---

### Virtual Machine

Name:

```
Pending
```

Operating System:

```
Pending
```

Public IP:

```
Pending
```

Notes:

```
Pending
```

---

### Log Analytics Workspace

Name:

```
Pending
```

Notes:

```
Pending
```

---

### Microsoft Sentinel

Status:

```
Pending
```

Notes:

```
Pending
```

---

## Screenshots Collected

Record screenshots obtained during the investigation.

| Screenshot | Status |
|------------|---------|
| Azure Resource Group | ☐ |
| Virtual Machine Overview | ☐ |
| Public IP Configuration | ☐ |
| Log Analytics Workspace | ☐ |
| Sentinel Overview | ☐ |
| Environment Diagram | ☐ |

---

## Findings

No findings at this stage.

The purpose of Mission 1 is environmental familiarization and preparation.

Any conclusions regarding suspicious activity should be deferred until evidence collection begins.

---

## Lessons Learned

*To be completed after mission completion.*

---

## Mission Completion Checklist

- [ ] Azure Resource Group created
- [ ] Windows VM created
- [ ] Public IP configured
- [ ] Log Analytics Workspace created
- [ ] Microsoft Sentinel enabled
- [ ] Environment documented
- [ ] Screenshots collected
- [ ] Investigator access verified
- [ ] Mission notes completed

---

## Mission Status

**Current Status:** In Progress

**Next Mission:** Mission 2 — First Contact

Mission 2 will begin the collection and analysis of authentication-related evidence.

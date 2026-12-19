# Day 1 Project Assignment — Fleet Health and Ticket Automation Desk

**Programme:** 450-Day AI Infrastructure Engineering Roadmap  
**Phase:** 1 — IT Support, Hardware and Operating Systems  
**Project:** Flagship Project 01 — Fleet Health and Ticket Automation Desk  
**Assignment status:** Ready to start  
**Environment:** Windows 11 (HP Victus); use local tools only

## 1. Project mission

Design the first foundation of an IT operations desk for a fictional organisation with 100 workstations and 20 servers.

The system will eventually maintain device inventory, track basic fleet health, manage support tickets, monitor service-level agreements (SLAs), and produce operational reports. Build it incrementally as the roadmap introduces the required skills.

**Important:** This is a learning simulation. Do not use real employer data, credentials, or confidential information. Do not deploy paid cloud resources for this assignment.

## 2. Day 1 objective

Create a clear, testable project specification before implementation.

By the end of this assignment, you should have:
- A concise problem statement and list of stakeholders.
- Functional and non-functional requirements.
- A first draft of the device inventory data fields.
- A first draft of the support-ticket data fields.
- Acceptance criteria for the first small release.
- A simple architecture sketch showing the planned flow of information.
- A local project workspace and evidence folder.

Do not build the full dashboard or automation system today.

## 3. Scenario

A fictional company, **Northstar Services**, operates:
- 100 employee workstations.
- 20 Linux and Windows servers.
- A small IT support team that receives incidents from employees.

The team currently tracks device details and support requests inconsistently. It needs a repeatable way to identify devices, record incidents, prioritise work, and report the status of its fleet.

Use fictional sample data only.

## 4. Requirements to define

### 4.1 Functional requirements

Write requirements in your own words and give each one an ID.

Your first release must consider:
1. Register a device with a unique asset ID.
2. Record hostname, device type, operating system, owner or department, and inventory date.
3. Record a basic device health state (for example: healthy, warning, critical, unknown).
4. Create a support ticket with a unique ticket ID.
5. Record a short issue description, priority, status, creation date, and assigned team or technician.
6. Update a ticket status and record its resolution notes.
7. Produce a simple inventory and ticket summary.

### 4.2 Non-functional requirements

Define how the system should behave, including:
- Data accuracy and validation.
- Usability for a small IT support team.
- Protection of sensitive information.
- Reliability and recoverability of records.
- Maintainability and clear documentation.
- Ability to grow beyond the initial 120 devices.

Avoid claiming enterprise-grade security or high availability at this early stage.

## 5. Initial data model

Create a draft table or CSV header for each entity.

### Device inventory — suggested fields

| Field | Purpose |
|---|---|
| asset_id | Unique inventory identifier |
| hostname | Device hostname |
| device_type | Workstation or server |
| operating_system | OS name and version |
| department | Fictional business department |
| health_status | Healthy, warning, critical, or unknown |
| last_checked | Date/time of last inventory check |

### Support ticket — suggested fields

| Field | Purpose |
|---|---|
| ticket_id | Unique ticket identifier |
| asset_id | Related device, if known |
| title | Short issue summary |
| description | Details of the reported issue |
| priority | Low, medium, high, or critical |
| status | Open, in progress, resolved, or closed |
| assigned_to | Fictional technician or team |
| created_at | Ticket creation date/time |
| resolved_at | Resolution date/time, if resolved |

You may improve these fields, but document why. Do not add real personal information.

## 6. Day 1 practical tasks

### Task A — Create your local workspace

In PowerShell:

```powershell
$project = Join-Path $HOME "Projects\fleet-health-ticket-desk"

New-Item -ItemType Directory -Force -Path $project | Out-Null

$folders = @(
    "docs",
    "data",
    "src",
    "tests",
    "reports",
    "evidence"
)

foreach ($folder in $folders) {
    New-Item -ItemType Directory -Force -Path (Join-Path $project $folder) | Out-Null
}

Get-ChildItem -Recurse $project
```

### Task B — Create the specification files

Create these files in your local project:
- `README.md`
- `docs/requirements.md`
- `docs/data-dictionary.md`
- `docs/architecture.md`

Write the problem statement, requirements, data fields, assumptions, and acceptance criteria in your own words.

### Task C — Draw the first architecture

Create a simple diagram (a hand-drawn diagram is acceptable for this first milestone) showing:

```text
IT staff / simulated device records
              |
              v
      Inventory and ticket data
              |
              v
      Validation and processing
              |
              v
      Summary reports (future dashboard)
```

Label which components exist today and which are planned for later. Do not present planned components as implemented.

### Task D — Define acceptance criteria

Write at least five statements that can be checked objectively. Examples:
- Every device record has a non-empty unique asset ID.
- Every ticket has a unique ticket ID.
- Ticket priority is restricted to the agreed values.
- A ticket can be linked to a known asset ID or marked as unlinked.
- Summary counts can be calculated from the records.

These are criteria to define and later test, not claims that the system already passes them.

## 7. Deliverables

Save your work in the local project workspace:

| Deliverable | Required evidence |
|---|---|
| Project README | Problem, scope, setup and current status |
| Requirements | Functional and non-functional requirements |
| Data dictionary | Field names, meanings, types and validation rules |
| Architecture draft | Diagram with implemented vs planned components labelled |
| Acceptance criteria | At least five testable statements |
| Workspace evidence | PowerShell folder listing or screenshot |

Keep generated data fictional. Do not include passwords, API keys, tokens, private addresses, or employer information in GitHub.

## 8. Review checklist

Before asking for review, confirm:

- [ ] I created the local project folders.
- [ ] I wrote the problem statement.
- [ ] I identified the system's users and stakeholders.
- [ ] I documented functional requirements.
- [ ] I documented non-functional requirements.
- [ ] I drafted device and ticket data fields.
- [ ] I created an architecture diagram.
- [ ] I wrote at least five acceptance criteria.
- [ ] I captured genuine evidence.
- [ ] I clearly marked planned features as planned.

## 9. What to send for review

When you finish, share:
1. The contents of your requirements and data-dictionary files.
2. Your architecture diagram or a screenshot.
3. The PowerShell output showing the folder structure.
4. Any questions, errors, or decisions you want reviewed.

I will review the design, identify gaps, and give you the next implementation task. Do not mark Day 1 complete until the work has been reviewed.

## 10. Scope boundary

This assignment is only the first project-definition milestone. Later milestones will introduce inventory collection, ticket workflows, simulated incidents, SLA calculations, monitoring, testing, and reporting at the appropriate point in the roadmap.

**No dashboard, production monitoring, cloud deployment, or automated remediation is required on Day 1.**

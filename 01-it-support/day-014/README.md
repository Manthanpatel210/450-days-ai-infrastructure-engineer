# Day 14 — Linux Services & systemd

**Roadmap phase:** Phase 1 — IT Support  
**TuteDude:** Linux, Module 05 — Linux Fundamentals. Follow the corresponding service-management/systemd lesson shown in the course; exact lecture title was not supplied.  
**Status:** Prepared; practical completion and learner evidence pending.

## Objective
Understand Linux services and use systemd tools to inspect service status, startup configuration and logs.

## 80/20 focus
- Service vs process
- systemd and systemctl
- Active vs enabled
- Start, stop, restart and enable
- journalctl service logs
- Safe troubleshooting before changing a service

## Daily time budget
- TuteDude: 60 minutes
- Free learning: 30 minutes
- Practical lab: 60 minutes
- GitHub documentation: 30 minutes
- Interview preparation: 30 minutes
- Total: 210 minutes

## Environment
Windows 11 + WSL2 Ubuntu 24.04.5 LTS. First verify that systemd is PID 1. WSL configuration can differ from a conventional Linux server.

## Safety
- Begin with read-only inspection.
- Do not stop/restart SSH or networking during a remote session without a recovery path.
- Do not change WSL configuration as part of this lab.
- Do not enable, disable or remove services without understanding their purpose.
- Never publish secrets or personal device identifiers.

## Completion criteria
Explain systemd, distinguish active from enabled, inspect service status and logs, and complete the SSH investigation challenge without making service changes.

**Current status:** Prepared only. Do not mark complete until the learner reports actual results.

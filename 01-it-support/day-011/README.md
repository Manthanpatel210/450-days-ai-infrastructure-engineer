# Day 11 — Linux Processes and System Monitoring

**Scheduled roadmap date:** 19 December 2026  
**Prepared on:** 20 December 2026  
**Roadmap phase:** Phase 1 — IT Support  
**TuteDude:** Linux, Module 05 — Linux Fundamentals (Day 1). Exact lecture title not supplied; follow the Day 1 lesson shown in the course.  
**Status:** Prepared; awaiting learner completion confirmation.

## 80/20 focus
Master the concepts and commands used to answer three operational questions: what is running, which resource is under pressure, and what evidence supports the diagnosis?

- Program vs process; PID and parent PID (PPID).
- `ps` for a process snapshot; `top` for live monitoring.
- `free -h` for memory; `uptime` for load averages; `df -h` for filesystem capacity.
- `pgrep` to find a process by name.
- `kill -TERM` to request graceful termination of a process you own.

## Daily time budget (210 minutes)
- TuteDude: 60 minutes
- Free learning: 30 minutes
- Practical lab and challenge: 60 minutes
- GitHub documentation: 30 minutes
- Interview preparation: 30 minutes

## Learning outcomes
- Explain what a process is and identify its PID and PPID.
- Inspect processes using `ps`, `top` and `pgrep`.
- Read basic CPU, memory, load and disk information.
- Safely start and stop a process created for this lab.
- Produce a short evidence-based system health observation.

## Project and interview alignment
This supports the Phase 1 IT inventory/troubleshooting project. Add process and resource observations to the project report using sanitized, non-sensitive information. In interviews, explain what you checked and why; do not claim production experience from this simulated lab.

## Safety
Use only the temporary process you start in this lab. Do not terminate unfamiliar system processes, use `kill -9` as a first step, or run stress tests. Never upload raw host reports, usernames, device identifiers or sensitive system data.

## Completion
Prepared only. Mark complete after the learner confirms the study, lab and practical challenge.

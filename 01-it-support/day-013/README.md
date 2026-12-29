# Day 13 — Linux Package Management

**Scheduled roadmap date:** 1 January 2027  
**Roadmap phase:** Phase 1 — IT Support  
**TuteDude:** Linux, Module 05 — Linux Fundamentals (Day 3). Exact lecture title was not supplied; follow the corresponding Day 3 lesson shown in the course.  
**Status:** Prepared; learner completion and practical evidence pending.

## 80/20 focus
Understand the Linux software package lifecycle and the most useful APT/dpkg commands:
- APT vs dpkg
- `sudo apt update`
- `apt search` and `apt show`
- `sudo apt install`
- `dpkg -l` and `dpkg -s`
- Safe package verification

## Daily time budget (210 minutes)
- TuteDude: 60 minutes
- Free learning: 30 minutes
- Practical lab and challenge: 60 minutes
- GitHub documentation: 30 minutes
- Interview preparation: 30 minutes

## Learning outcomes
- Explain packages, repositories, APT and dpkg.
- Refresh package indexes and search for software.
- Inspect package details and installed status.
- Install and verify a small diagnostic utility.
- Recognize common package-management errors.

## Practical mastery sequence
Learn → Understand → Demonstrate → Guided lab → Independent challenge → Verify → Document evidence.

## Lab environment
Windows 11 with WSL2 Ubuntu 24.04.5 LTS. Run Linux commands inside Ubuntu, not PowerShell.

## Project and interview alignment
Package management is a core Linux administration skill supporting Project 01 (Fleet Health & Ticket Automation Desk) and Project 02 (Linux Server Administration & Hardening). This lesson is a learning lab, not a claim of production experience.

## Safety
- Use Ubuntu's configured trusted repositories.
- Read package actions before confirming installation.
- Do not run `sudo apt upgrade`, `sudo apt full-upgrade` or `sudo apt autoremove` in this lab.
- Do not remove system packages.
- Never install software from an unknown script or untrusted repository.
- Do not publish secrets or machine-identifying information.

## Completion criteria
1. Explain APT vs dpkg.
2. Successfully inspect a package and its installed status.
3. Refresh package indexes.
4. Install or verify the approved lab utility.
5. Launch it and verify its version.
6. Complete the independent challenge and explain the evidence.

**Current status:** Prepared only. Do not mark complete until the learner reports the actual results.

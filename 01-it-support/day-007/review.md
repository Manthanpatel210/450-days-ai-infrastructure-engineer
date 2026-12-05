# Week 1 Review — Concepts and Self-Correction

Use this page after attempting the assessment. First mark the topics you can explain without notes. Then revisit the relevant day's notes for any gaps.

## Day-by-day review

| Day | Topic | You should be able to explain |
|---|---|---|
| Day 1 | Computer hardware and OS | CPU, RAM, SSD, motherboard, OS, hardware vs software |
| Day 2 | Linux navigation and files | Paths, `pwd`, `ls`, `cd`, `mkdir`, `touch`, `cp`, `mv` |
| Day 3 | Linux commands and system information | `uname`, `/etc/os-release`, `free`, `df`, `ps`, `grep`, help pages |
| Day 4 | Virtualization basics | Host, guest, hypervisor, Type 1 and Type 2 |
| Day 5 | VM resource planning | vCPU, vRAM, virtual disk, vNIC, NAT, bridged, host-only |
| Day 6 | VM lifecycle and recovery | Shutdown, pause, snapshot, clone, backup |

## Common corrections

- RAM is temporary working memory; SSD storage retains data when power is off.
- The kernel is the core of the operating system; a distribution packages the kernel with utilities and software.
- `pwd` prints the current directory; `whoami` prints the current user; `ls` lists directory contents.
- An absolute path starts from the root directory (for example, `/etc`); a relative path is interpreted from the current directory (for example, `documents/file.txt`).
- `>` overwrites/creates output; `>>` appends output.
- `chmod 600 file` grants read/write to the owner and no permissions to group or others.
- `df -h` reports filesystem space; `free -h` reports memory/swap; `ps` reports processes.
- Type 1 hypervisors run directly on hardware; Type 2 hypervisors run on a host OS.
- NAT, bridged, and host-only networking have different network exposure and connectivity.
- Snapshots are not independent backups.

## Correction method

For every missed question:
1. Write the correct concept in your own words.
2. Add one practical example.
3. Run a safe command or draw a small diagram if it helps.
4. Re-answer the question without looking at the notes.

## Readiness check

You are ready to proceed when you can explain the basic concepts clearly and score around 70/100 or better. If your score is lower, spend the next study session reviewing weak topics without dropping future roadmap skills. We can extend the schedule if needed.

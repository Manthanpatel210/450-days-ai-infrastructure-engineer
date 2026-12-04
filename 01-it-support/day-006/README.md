# Day 6 — VM Lifecycle, Snapshots, Cloning and Recovery

**Scheduled date:** Saturday, 5 December 2026  
**Phase:** 1 — IT Support  
**Total study time:** 210 minutes

## Objective
Understand the lifecycle of a virtual machine, the difference between snapshots, clones and backups, and how to plan safe recovery operations.

## Study schedule
| Activity | Time |
|---|---:|
| TuteDude Linux, Module 03 — Virtualization, Day 6 lesson | 60 min |
| Free learning | 30 min |
| Practical lab | 60 min |
| GitHub documentation | 30 min |
| Interview preparation | 30 min |
| **Total** | **210 min** |

Use the Day 6 lesson displayed in TuteDude. The exact lecture title and timestamps are not recorded here, so they are not guessed.

## Learning outcomes
- Describe common VM states and lifecycle operations.
- Distinguish pause, suspend, save state, shutdown, and power off.
- Explain snapshots, clones, and independent backups.
- Understand full versus linked clones at a high level.
- Plan a simple VM change-and-rollback workflow.
- Explain why recovery copies must be tested.

## Free learning
Use the official VirtualBox manual sections on snapshots and cloning:
- https://www.virtualbox.org/manual/ch01.html#snapshots
- https://www.virtualbox.org/manual/ch01.html#cloningvms

For a video, search YouTube for: **VirtualBox snapshots and cloning explained for beginners**. Choose a current tutorial that demonstrates the concepts; do not install or run VirtualBox as part of today's lab.

## Lab
Follow [lab-steps.md](lab-steps.md). This is a paper-based lifecycle and recovery exercise. Do not install a hypervisor, create a VM, or change BIOS/UEFI settings today.

## Interview preparation
Review the 10 questions in [notes.md](notes.md) and practise explaining your answers aloud.

## Security
- Take a snapshot before a risky change only when appropriate.
- Do not treat snapshots as independent backups.
- Store backups separately from the original VM and protect access to them.
- Verify the integrity of downloaded installation media.
- Shut down guests cleanly when possible.
- Test recovery procedures; an untested backup may fail when needed.

## Completion
This page records the study plan, not proof of completion. Mark the day complete only after the study and lab have actually been done.

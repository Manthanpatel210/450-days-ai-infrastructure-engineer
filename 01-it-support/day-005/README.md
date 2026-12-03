# Day 5 — Virtual Machine Architecture and Resource Planning

**Scheduled date:** Friday, 4 December 2026  
**Phase:** 1 — IT Support  
**Total study time:** 210 minutes

## Objective
Explain the virtual hardware inside a VM and plan CPU, memory, storage, and networking safely. This is a planning and host-inspection lab only. Do not install a hypervisor or start a new VM today.

## Study schedule
| Activity | Time |
|---|---:|
| TuteDude Linux, Module 03 — Virtualization, Day 5 lesson | 60 min |
| Free learning | 30 min |
| Practical lab | 60 min |
| GitHub documentation | 30 min |
| Interview preparation | 30 min |
| **Total** | **210 min** |

The exact TuteDude lecture title and timestamps are not recorded here; use the Day 5 lesson shown in the course.

## Learning outcomes
- Identify vCPU, vRAM, virtual disk, vNIC, virtual firmware, and ISO image.
- Explain NAT, bridged, and host-only networking.
- Distinguish dynamically allocated and fixed-size virtual disks.
- Estimate whether a host has enough spare resources for a guest.
- Explain why VM resource allocation must leave capacity for the host.

## Free learning
Read AWS's beginner explanation of virtual machines: https://aws.amazon.com/what-is/virtual-machine/  
Optional reference on VM components and host resource planning: https://drpranayjha.com/anatomy-of-a-virtual-machine/

## Lab
Follow [lab-steps.md](lab-steps.md) and save a host resource report locally. Do not commit personal device identifiers or sensitive information.

## Interview preparation
Review the 10 questions in [notes.md](notes.md) and explain each answer aloud.

## Security
- Use NAT as the normal starting point for a simple guest that needs outbound internet.
- Use host-only networking for isolated lab communication.
- Do not use bridged networking casually on public or untrusted networks.
- Disable shared folders, clipboard, and drag-and-drop when testing untrusted guests.
- Keep host OS and hypervisor patched; use trusted OS images.
- A snapshot is not a backup.

## Completion
This page records the plan, not proof of completion. Mark the day complete only after the study and lab have actually been done.

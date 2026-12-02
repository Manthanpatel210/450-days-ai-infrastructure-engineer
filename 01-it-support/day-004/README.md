# Day 004 — Virtualization Fundamentals and Virtual Machines

**Roadmap day:** 4 of 450  
**Scheduled date:** Thursday, 3 December 2026  
**Phase:** 01 — IT Support  
**TuteDude:** Linux Module 03 — Virtualization (scheduled Days 4–6)  
**Study time:** 210 minutes (3 hours 30 minutes)

## Learning objectives

By the end of this session, I should be able to:
- Explain virtualization and why organisations use it.
- Distinguish a physical host, host operating system, hypervisor, virtual machine and guest operating system.
- Explain Type 1 (bare-metal) and Type 2 (hosted) hypervisors.
- Identify virtual CPU, virtual RAM, virtual disk and virtual network interface.
- Explain resource allocation, isolation and VM use cases.
- Inspect whether hardware virtualization is enabled on my Windows computer.
- Identify the WSL2 distributions installed on my computer.

## Daily schedule

| Activity | Time |
|---|---:|
| TuteDude Linux — Module 03 Virtualization, Day 4 lesson shown in the course | 60 min |
| Free learning — virtualization and hypervisor fundamentals | 30 min |
| Practical Windows/WSL inspection lab | 60 min |
| GitHub documentation and review | 30 min |
| Interview preparation | 30 min |
| **Total** | **210 min** |

## TuteDude syllabus accuracy

The supplied roadmap schedule identifies Module 03 as Virtualization across Days 4–6. Exact lecture titles and timestamps have not been supplied. Follow the actual Day 4 lesson displayed in TuteDude and record its title and timestamp. Do not invent lecture names.

## Free-learning assignment

Watch **What is Virtualization and Hypervisor? Beginner Guide (2026)** by ProgrammingKnowledge:

https://www.youtube.com/watch?v=T31h2b-C9Uk

Watch 30 minutes. Focus on virtual machines, Type 1 vs Type 2 hypervisors, resource allocation and isolation.

## Practical lab

Follow [lab-steps.md](lab-steps.md) and use [commands.md](commands.md).

**Hardware-aware lab note:** This learning setup currently has 8 GB RAM. Today's lab is deliberately an inspection and design exercise; do not install or start an additional full desktop VM today. Running a second operating system can put pressure on available memory. We will assess capacity and choose a safe next step before any VM installation.

The lab records:
- Windows physical memory and processor details.
- Whether firmware virtualization is enabled (where Windows exposes the property).
- Whether a hypervisor is detected.
- WSL status and installed distributions.

It then creates a small VM design worksheet. This is a planning exercise, not proof that a new VM was created.

## Core concepts

- **Host:** the physical computer providing resources.
- **Host OS:** the operating system installed on the physical computer.
- **Hypervisor:** the software layer that creates and manages VMs.
- **VM:** a software-defined computer with virtual hardware.
- **Guest OS:** the operating system installed inside a VM.
- **Type 1 hypervisor:** runs directly on the physical hardware.
- **Type 2 hypervisor:** runs as an application on a host operating system.

Oracle VirtualBox is a Type 2 hosted hypervisor. A VM can be configured with virtual CPU, memory, disk and network devices. See the official Oracle documentation in the course notes.

## Interview preparation — 10 questions

1. What is virtualization?
2. What is a virtual machine?
3. What is the difference between a host and a guest?
4. What does a hypervisor do?
5. Explain Type 1 vs Type 2 hypervisors.
6. Give one example of each hypervisor type.
7. What resources can be assigned to a VM?
8. Why should you avoid allocating all host RAM to a VM?
9. What is a common use case for server virtualization?
10. Why is virtualization important for cloud computing?

### Short model answers

1. Virtualization abstracts physical computing resources so multiple isolated virtual environments can share one physical system.
2. A VM is a software-defined computer with virtual CPU, memory, storage and network devices.
3. The host provides the physical resources; the guest OS runs inside a VM.
4. A hypervisor creates, runs and manages virtual machines and allocates resources to them.
5. Type 1 runs directly on hardware; Type 2 runs on top of an existing host OS.
6. VMware ESXi and Microsoft Hyper-V are common Type 1 examples; Oracle VirtualBox is a Type 2 example.
7. Virtual CPU, RAM, virtual disk, network interfaces and other virtual devices.
8. The host OS and its applications also need memory; over-allocation can make the host slow or unstable.
9. Consolidating several server workloads onto fewer physical servers, while keeping them logically separated.
10. Cloud providers use virtualization to provide isolated, configurable compute environments to customers.

## Security and operational safety

- Keep the host OS patched and protect hypervisor management access.
- Use trusted operating-system ISO images and official hypervisor downloads.
- Isolate untrusted guests from sensitive host files and networks.
- Do not expose shared folders, clipboard or USB devices unless needed.
- Snapshots are not backups; maintain separate backups for important data.
- Do not upload serial numbers, hostnames, passwords, tokens, private keys or personal data.

## Completion checklist

- [ ] Completed 60 minutes of TuteDude Module 03 Day 4 content.
- [ ] Recorded the actual lecture title and timestamp.
- [ ] Watched 30 minutes of the assigned video.
- [ ] Explained host, guest, VM and hypervisor.
- [ ] Explained Type 1 vs Type 2 hypervisors.
- [ ] Checked Windows virtualization and memory information.
- [ ] Checked WSL status and installed distributions.
- [ ] Created the VM design worksheet.
- [ ] Answered all 10 interview questions.
- [ ] Saved only genuine, privacy-checked screenshots.

## Reflection — complete after the lab

- What is the difference between the host OS and guest OS?
- Which hypervisor type is VirtualBox?
- Does Windows report firmware virtualization as enabled?
- Why did you avoid starting another VM during today's lab?
- What would you check before allocating RAM to a VM?

**Status:** Prepared for study. Do not mark Day 4 complete until the study and lab are actually completed.

# Day 4 Notes — Virtualization Fundamentals

## 1. What is virtualization?

Virtualization is the abstraction of physical computing resources into software-defined resources. It allows multiple virtual environments to share one physical computer or server.

For example, one physical server may host several VMs, each with its own guest operating system and applications. This can improve hardware utilisation and make environments easier to provision, isolate, copy and manage.

## 2. Key terms

| Term | Meaning |
|---|---|
| Physical host | The real computer or server supplying hardware resources |
| Host OS | Operating system installed on the physical computer, when the hypervisor uses one |
| Hypervisor | Software layer that creates and manages virtual machines |
| Virtual machine (VM) | A software-defined computer with virtual hardware |
| Guest OS | Operating system running inside a VM |
| Virtual CPU (vCPU) | CPU capacity presented to a VM |
| Virtual RAM | Memory assigned to a VM |
| Virtual disk | File or logical storage presented as a disk to a VM |
| Virtual NIC | Virtual network interface presented to a VM |

## 3. How a VM works

1. The physical computer provides CPU, RAM, storage and network connectivity.
2. The hypervisor creates virtual hardware for a VM.
3. The VM is configured with resources such as vCPUs, memory and a virtual disk.
4. A guest operating system is installed on the virtual disk.
5. Applications run inside the guest OS.
6. The hypervisor manages access to the underlying physical resources.

A VM behaves like a separate computer from the guest OS perspective, but it shares the host's physical resources.

## 4. Type 1 vs Type 2 hypervisors

**Type 1 — bare-metal**
- Runs directly on physical hardware.
- Common in enterprise data centres and server virtualisation.
- Examples include VMware ESXi and Microsoft Hyper-V.

**Type 2 — hosted**
- Runs as an application on an existing host OS.
- Useful for desktop testing, learning and development.
- Oracle VirtualBox is a Type 2 hypervisor.

Do not confuse the hypervisor with the guest OS. The hypervisor manages the VM; the guest OS runs inside it.

## 5. Why organisations use virtualization

- **Server consolidation:** run multiple workloads on fewer physical servers.
- **Isolation:** separate workloads into distinct VM environments.
- **Testing:** test operating systems and software without replacing the host OS.
- **Provisioning:** create repeatable environments more quickly.
- **Portability:** export or move supported VM images between compatible platforms.
- **Recovery:** restore a VM from a properly maintained backup or replica.

Virtualization is a foundational technology behind many cloud compute services.

## 6. Resource allocation

A VM can be assigned:
- vCPU count.
- RAM amount.
- Virtual disk capacity.
- Network adapters.
- Other virtual devices.

Resource allocation must be balanced. The host OS and other applications still need CPU, memory and disk capacity. Assigning too much RAM to guests can cause host performance problems.

A dynamically allocated virtual disk grows as data is written, up to its configured maximum. It does not mean the host has unlimited physical storage.

## 7. Isolation and security

VMs provide logical separation, but isolation should not be treated as an absolute security guarantee. Hypervisor vulnerabilities, unsafe shared folders, bridged networking and copied secrets can create risks.

Good practices:
- Keep the host OS and hypervisor updated.
- Use trusted guest OS installation images.
- Limit shared folders and clipboard integration.
- Use least privilege in the guest.
- Restrict guest network access when appropriate.
- Back up important VM data separately.

A snapshot captures a point-in-time VM state for rollback or testing. It is not a substitute for an independent backup.

## 8. WSL2 and virtualisation

WSL2 uses a lightweight virtual machine to run a real Linux kernel integrated with Windows. It is not the same user experience as creating and managing a full desktop VM in VirtualBox, but it is an example of virtualisation technology supporting a Linux environment on Windows.

Useful Windows commands for today's inspection:
- `wsl --status`
- `wsl --list --verbose`

## 9. Hardware-aware learning

This lab environment has 8 GB of installed RAM. For this session, inspect virtualization capability and design a VM configuration on paper rather than starting another guest OS. Before running a full VM, check free host memory, storage, firmware virtualization and whether other virtualisation workloads are active.

## 10. Authoritative reading

- Oracle, About VirtualBox: https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/Introduction.html
- Oracle, Configuring Virtual Machines: https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/BasicConcepts.html

## Day 4 takeaway

Virtualization allows multiple isolated software-defined computers to share physical hardware. Understanding hosts, guests, hypervisors and resource allocation is essential for IT support, cloud computing and data-centre operations.

# Day 5 Notes — VM Architecture and Resource Planning

## 1. Virtual hardware

A VM behaves like a separate computer, but its hardware is software-defined and managed by a hypervisor.

| VM component | Meaning | Physical-world comparison |
|---|---|---|
| vCPU | Virtual processor presented to the guest | CPU capacity |
| vRAM | Memory assigned to the guest | RAM |
| Virtual disk | File or virtual volume presented as a disk | SSD/HDD |
| vNIC | Virtual network interface | Ethernet/Wi-Fi adapter |
| Virtual firmware | BIOS/UEFI-like boot environment | System firmware |
| ISO image | Bootable installation media | DVD/USB installer |

The hypervisor maps guest requests to physical host resources. A vCPU is not a dedicated physical core in every setup; scheduling depends on the hypervisor and host load.

## 2. CPU and memory planning

- Give a VM only the resources its workload needs.
- More vCPUs do not automatically make a VM faster.
- A running VM's assigned memory is unavailable for ordinary host use in many common configurations.
- Leave enough RAM for Windows, background services, browser tabs, and WSL.
- Monitor host performance; memory pressure can make both host and guest slow.

**This laptop's known constraint:** 8 GB installed RAM. Therefore, today's work is inspection and design only. Do not launch a new desktop VM yet.

## 3. Virtual disk choices

- **Dynamically allocated / thin:** the virtual disk file grows as data is written, up to its configured maximum. It saves initial host storage but still needs free disk space as it grows.
- **Fixed / thick:** the configured capacity is generally reserved up front. It can make storage use more predictable but consumes space immediately.
- A virtual disk's maximum capacity is not the same as the host disk space currently occupied.

## 4. VM network modes

| Mode | Typical behaviour | Common use |
|---|---|---|
| NAT | Guest reaches external networks through the host; unsolicited inbound access is usually not directly exposed | Beginner guest needing internet |
| Bridged | Guest appears as another device on the physical LAN | Lab requiring direct LAN presence |
| Host-only | Guest communicates with host and other host-only guests; normally no external network by default | Isolated practice network |

Exact behaviour and names can vary by hypervisor. Treat bridged networking carefully, especially on public Wi-Fi.

## 5. ISO and installation

An ISO is an image file used as virtual installation media. A VM can boot from an ISO to install a guest OS onto its virtual disk. Download operating-system images only from official sources and verify checksums where provided.

## 6. Example design (paper exercise only)

A future lightweight Ubuntu Server practice VM might be designed with:
- Guest OS: supported Ubuntu Server LTS, 64-bit
- vCPU: 1 initially
- vRAM: 1–2 GB only if host capacity and guest requirements permit
- Virtual disk: 20 GB maximum, dynamically allocated
- Network: NAT for initial package updates
- Shared folders/clipboard: disabled unless specifically needed
- Snapshot: optional short-term rollback before a risky change
- Backup: separate copy of important VM data while the VM is shut down or using a supported backup method

These are planning values, not approval to create the VM on an 8 GB host. Reassess available RAM, free storage, and host workload first.

## 7. Snapshot versus backup

A snapshot records a point-in-time VM state and often depends on the original virtual disk chain. It is useful for short-term rollback, but it is not an independent backup and should not be the only recovery plan.

## Key takeaway

A good VM design balances guest needs, host capacity, networking, storage, and security. Start small, measure, and increase resources only when evidence shows a need.

# Day 5 Lab — VM Resource Planning

**Duration:** 60 minutes  
**Environment:** Windows PowerShell  
**Mode:** Host inspection and design only. Do not install VirtualBox/VMware, change BIOS settings, or start another VM today.

## Part A — Inspect the host (20 minutes)

1. Open Windows PowerShell.
2. Run the RAM, CPU, free-memory, drive-capacity, and WSL commands in [commands.md](commands.md).
3. Open Task Manager → Performance → CPU and note the Virtualization status.
4. Record only these non-sensitive facts:
   - Installed RAM (GB)
   - CPU model and logical processor count
   - Virtualization firmware status (if reported)
   - Approximate free space on the drive where a VM would be stored
   - Whether WSL is installed and its version

Do not record serial numbers, Windows product keys, usernames, or device IDs.

## Part B — Understand the VM settings (15 minutes)

Write one or two sentences for each:
1. What does vCPU mean?
2. Why should a VM not be assigned all host RAM?
3. What is the difference between a virtual disk's maximum capacity and current host disk usage?
4. When would NAT be preferable to bridged networking?
5. Why is host-only networking useful in a lab?

## Part C — Design a future VM (15 minutes)

Complete this table in your local notes. This is a paper design, not an instruction to create it today.

| Setting | Your proposed choice | Reason |
|---|---|---|
| Guest OS | Ubuntu Server LTS (64-bit) | Linux administration practice |
| vCPU | 1 | Start with low CPU demand |
| vRAM | 1–2 GB only if safely available | Keep resources for Windows |
| Virtual disk | 20 GB maximum, dynamic | Limit initial host storage use |
| Network | NAT | Outbound updates with less LAN exposure |
| Shared folders | Off initially | Reduce host/guest coupling |
| Clipboard/drag-and-drop | Off initially | Reduce data transfer paths |

Because the laptop has 8 GB RAM, do not launch this VM until host free memory, disk space, and the overall workload have been checked and the setup is approved.

## Part D — Save your report (10 minutes)

1. Run the report commands in [commands.md](commands.md).
2. Open the report and confirm it contains the expected sections.
3. Keep the report on your computer. Do not upload raw device reports to a public repository.
4. In your GitHub notes, write a short, non-sensitive summary of the host capacity and your VM design.

## Expected result

You should be able to explain each virtual hardware component, compare NAT/bridged/host-only networking, and justify why a small VM must not consume the host's available memory.

## Safety stop

If Windows becomes slow, memory is nearly exhausted, or storage is low, stop the lab. Do not change BIOS/UEFI or Windows virtualization features as part of this exercise.

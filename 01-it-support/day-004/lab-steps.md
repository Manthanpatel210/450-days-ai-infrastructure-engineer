# Day 4 Hands-On Lab — Inspect Virtualization and Design a VM

**Environment:** Windows 11 + Ubuntu/WSL  
**Estimated time:** 60 minutes  
**Goal:** inspect host virtualization capability, understand your existing WSL environment and design a safe VM configuration.

> This is an inspection and design lab. Do not install VirtualBox, change BIOS/UEFI settings or start another full VM today.

## Part A — Inspect the host (15 minutes)

Open Windows PowerShell and run:

```powershell
Get-CimInstance Win32_ComputerSystem |
  Select-Object Manufacturer, Model, TotalPhysicalMemory

Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled

Get-CimInstance Win32_ComputerSystem |
  Select-Object HypervisorPresent
```

Record the CPU name, logical processor count, installed memory and reported virtualization properties. If a property is blank or unavailable, record that rather than guessing.

## Part B — Check Task Manager (5 minutes)

1. Press Ctrl + Shift + Esc.
2. Open Performance.
3. Select CPU.
4. Locate the Virtualization status.
5. Record Enabled or Disabled.

Do not enter BIOS/UEFI or change firmware settings today.

## Part C — Inspect WSL (10 minutes)

In PowerShell:

```powershell
wsl --status
wsl --list --verbose
```

Record which distributions are installed and whether they use WSL 1 or WSL 2. WSL2 uses a lightweight VM to run its Linux kernel.

## Part D — Create a local report (10 minutes)

Run the report commands in [commands.md](commands.md). Confirm that the report file exists and read it.

Do not upload the full report publicly without reviewing it for hostnames, usernames and other personal details.

## Part E — Design a VM on paper (15 minutes)

Create a simple VM design worksheet. Use these headings:

- VM name:
- Purpose:
- Guest operating system:
- Hypervisor type:
- vCPU allocation:
- RAM allocation:
- Virtual disk maximum size:
- Network mode:
- Backup plan:
- Security controls:

Example design for a future lightweight Linux server lab (planning example only):
- VM name: `ubuntu-server-lab`
- Purpose: practise Linux server administration
- Guest OS: Ubuntu Server LTS (choose a currently supported release when building)
- Hypervisor type: Type 2 hosted hypervisor for a desktop lab
- vCPU: 1
- RAM: 2 GB
- Virtual disk: 20 GB maximum, dynamically allocated
- Network: NAT for basic outbound connectivity
- Backup: separate copy/export of important VM data; snapshot is not the backup
- Security: updates, strong guest credentials, no unnecessary shared folders

This is a sample configuration, not an instruction to create the VM now. Your current 8 GB host memory means we should check available memory and overall performance before running a guest OS.

## Part F — Review (5 minutes)

Answer:
1. What is the host?
2. What is the guest?
3. What does the hypervisor do?
4. Which hypervisor type is VirtualBox?
5. Why is resource allocation important?

## Evidence

Take genuine screenshots of:
- Task Manager CPU page showing virtualization status.
- PowerShell CPU and memory inspection (hide details you do not want to share).
- WSL distribution list.
- Your completed VM design worksheet.

Only add screenshots after reviewing them for private information. Store them in this day's `screenshots/` folder.

## Success criteria

- You inspected host CPU and memory.
- You checked firmware virtualization status without changing it.
- You identified WSL distributions.
- You can explain Type 1 vs Type 2.
- You completed a realistic VM design worksheet.
- You understand why snapshots and backups are different.

Do not mark the lab complete until you personally perform and verify it.

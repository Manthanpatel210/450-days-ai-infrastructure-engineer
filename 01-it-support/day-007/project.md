# Week 1 Mini-Project — IT Support System Inventory Report

**Time:** 60 minutes  
**Project type:** Beginner IT Support + Linux fundamentals  
**Environment:** Windows 11 PowerShell and existing Ubuntu WSL installation

## Project objective

Create a simple local inventory report describing the computer's operating system, processor, installed memory, storage capacity, and basic Linux environment. This is a foundation for IT asset inventory and troubleshooting documentation.

## Safety and privacy

- Run commands locally on your own computer.
- Do not collect or publish serial numbers, product keys, account names, private IP addresses, or device IDs.
- Do not upload the raw report to a public GitHub repository.
- Share only a short sanitized summary such as RAM capacity, OS family, CPU core count, and WSL availability.
- Do not install or start a new VM. Your laptop has 8 GB RAM and this project does not require one.

## Part A — Windows host inventory (20 minutes)

Open Windows PowerShell and run:

```powershell
$ReportDir = Join-Path $HOME "week1-it-inventory"
New-Item -ItemType Directory -Force -Path $ReportDir | Out-Null

"=== Operating System ===" | Out-File "$ReportDir\windows-inventory.txt"
Get-CimInstance Win32_OperatingSystem |
  Select-Object Caption, Version, OSArchitecture |
  Format-List | Out-File "$ReportDir\windows-inventory.txt" -Append

"=== Processor ===" | Out-File "$ReportDir\windows-inventory.txt" -Append
Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors |
  Format-List | Out-File "$ReportDir\windows-inventory.txt" -Append

"=== Installed Memory ===" | Out-File "$ReportDir\windows-inventory.txt" -Append
Get-CimInstance Win32_ComputerSystem |
  Select-Object @{Name="InstalledRAM_GB";Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}} |
  Format-List | Out-File "$ReportDir\windows-inventory.txt" -Append

"=== Storage ===" | Out-File "$ReportDir\windows-inventory.txt" -Append
Get-PSDrive -PSProvider FileSystem |
  Select-Object Name,
    @{Name="FreeGB";Expression={[math]::Round($_.Free / 1GB, 2)}} |
  Format-Table -AutoSize | Out-File "$ReportDir\windows-inventory.txt" -Append

Get-Content "$ReportDir\windows-inventory.txt"
```

## Part B — Linux/WSL inventory (20 minutes)

Open Ubuntu (WSL), then run:

```bash
mkdir -p ~/week1-it-inventory

{
  echo "=== Linux Distribution ==="
  cat /etc/os-release
  echo "=== Kernel ==="
  uname -r
  echo "=== Current User ==="
  whoami
  echo "=== Memory ==="
  free -h
  echo "=== Filesystem ==="
  df -h
  echo "=== Block Devices ==="
  lsblk
} > ~/week1-it-inventory/linux-inventory.txt

cat ~/week1-it-inventory/linux-inventory.txt
```

This file is local to your WSL environment. Keep it private.

## Part C — Write a sanitized summary (10 minutes)

Create a short summary in your notes using this structure:

```text
Week 1 IT Inventory Summary
Host OS: Windows 11
Linux environment: Ubuntu on WSL (version: ...)
Installed RAM: ... GB
CPU cores: ...
Logical processors: ...
Free storage: ... GB (approximate)
Linux kernel: ...
Virtualization firmware status: ... (if known)
Main observation: ...
```

Do not add serial numbers, usernames, IP addresses, or exact device identifiers.

## Part D — Basic troubleshooting observation (10 minutes)

Write three observations:
1. Is memory capacity likely to limit running another VM on this host?
2. Is there enough free storage for a future lab VM? Explain your answer.
3. What would you check before installing or running a hypervisor?

## Expected deliverables

- Local Windows inventory report.
- Local Linux inventory report.
- Sanitized Week 1 summary for your GitHub notes.
- Three troubleshooting observations.

## Completion evidence

You can share the sanitized summary and any errors you encountered. Do not upload the raw reports. The project is not complete until the commands have been run and the observations written.

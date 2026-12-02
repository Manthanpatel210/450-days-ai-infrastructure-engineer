# Day 4 Command Reference — Virtualization Inspection

Today's lab uses Windows PowerShell for host inspection and WSL commands to inspect Linux environments. These are read-only checks.

## 1. Check physical memory and computer model

Run in Windows PowerShell:

```powershell
Get-CimInstance Win32_ComputerSystem |
  Select-Object Manufacturer, Model, TotalPhysicalMemory
```

The memory value is shown in bytes. Windows Task Manager also displays installed memory in a more readable format.

## 2. Check CPU and firmware virtualization status

```powershell
Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled
```

The `VirtualizationFirmwareEnabled` property may not be reported consistently by every platform. Cross-check with Task Manager.

## 3. Check whether Windows detects a hypervisor

```powershell
Get-CimInstance Win32_ComputerSystem |
  Select-Object HypervisorPresent
```

A detected hypervisor may be present because Windows features such as WSL2 or other virtualization services use it. This is not by itself proof that a separate VirtualBox VM is configured.

## 4. Check WSL status and distributions

```powershell
wsl --status
wsl --list --verbose
```

The verbose list shows installed distributions and whether each uses WSL version 1 or 2.

## 5. Save a local lab report

```powershell
$Lab = Join-Path $HOME "day4-virtualization-lab"
New-Item -ItemType Directory -Force -Path $Lab | Out-Null

Get-CimInstance Win32_ComputerSystem |
  Select-Object Manufacturer, Model, TotalPhysicalMemory, HypervisorPresent |
  Out-File (Join-Path $Lab "host-report.txt")

Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled |
  Out-File (Join-Path $Lab "host-report.txt") -Append

wsl --status |
  Out-File (Join-Path $Lab "host-report.txt") -Append

wsl --list --verbose |
  Out-File (Join-Path $Lab "host-report.txt") -Append

Get-Content (Join-Path $Lab "host-report.txt")
```

## 6. Alternative GUI check

1. Press Ctrl + Shift + Esc to open Task Manager.
2. Select Performance.
3. Select CPU.
4. Find the **Virtualization** status.

Record whether it says Enabled or Disabled.

## Important

- Run these checks in Windows PowerShell, not the Ubuntu terminal.
- Do not change BIOS/UEFI settings as part of today's lab.
- Do not enable or disable Windows features today.
- Do not install a hypervisor or create a new VM during this inspection exercise.
- Do not publish the complete host report if it contains information you prefer to keep private.

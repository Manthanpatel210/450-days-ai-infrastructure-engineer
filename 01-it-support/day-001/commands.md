# Day 001 — Windows Inspection Commands

These commands are intended for basic inspection. Run them in PowerShell; they do not intentionally change system configuration.

## Open PowerShell
1. Open Start.
2. Search for **PowerShell**.
3. Open Windows PowerShell or Terminal.
4. Run each command separately.

## Commands

### Computer name
```powershell
hostname
```

### Windows and system summary
```powershell
systeminfo
```

### Detailed computer information
```powershell
Get-ComputerInfo
```

### CPU details
```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

### Installed memory modules
```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object Manufacturer, Capacity, Speed
```

### Disk volumes and free space
```powershell
Get-Volume | Select-Object DriveLetter, FileSystem, Size, SizeRemaining
```

## Windows graphical tools
- `msinfo32` — System Information.
- Task Manager → Performance — CPU, memory, disk, and GPU overview.
- `dxdiag` — DirectX and graphics information.
- Disk Management — inspect disks and partitions. Do not format, delete, or resize anything during this introductory lab.

## Safety
- Do not publish serial numbers, device IDs, usernames, network details, or other personal information.
- Never paste passwords, API keys, recovery keys, or private credentials into GitHub.
- Do not run commands you do not understand, especially commands that modify partitions, firmware, drivers, or security settings.

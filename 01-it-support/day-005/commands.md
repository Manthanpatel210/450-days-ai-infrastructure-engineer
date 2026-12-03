# Day 5 Commands — Windows Host Resource Inspection

Run these commands in **Windows PowerShell**, not inside Ubuntu/WSL. They inspect the host; they do not create or start a VM.

## 1. Check installed RAM and model
```powershell
Get-CimInstance Win32_ComputerSystem |
  Select-Object Manufacturer, Model,
    @{Name="InstalledRAM_GB";Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}}
```

## 2. Check processor and virtualization status
```powershell
Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors,
    VirtualizationFirmwareEnabled
```

## 3. Check current free memory
```powershell
Get-CimInstance Win32_OperatingSystem |
  Select-Object @{Name="FreePhysicalMemory_GB";Expression={[math]::Round($_.FreePhysicalMemory / 1MB, 2)}},
    @{Name="TotalVisibleMemory_GB";Expression={[math]::Round($_.TotalVisibleMemorySize / 1MB, 2)}}
```

## 4. Check drive capacity
```powershell
Get-PSDrive -PSProvider FileSystem |
  Select-Object Name,
    @{Name="UsedGB";Expression={[math]::Round($_.Used / 1GB, 2)}},
    @{Name="FreeGB";Expression={[math]::Round($_.Free / 1GB, 2)}}
```

## 5. Check WSL status
```powershell
wsl --status
wsl --list --verbose
```

## 6. Save a local host report
```powershell
$Lab = Join-Path $HOME "day5-vm-planning"
New-Item -ItemType Directory -Force -Path $Lab | Out-Null

"=== Computer ===" | Out-File "$Lab\host-report.txt"
Get-CimInstance Win32_ComputerSystem |
  Select-Object Manufacturer, Model,
    @{Name="InstalledRAM_GB";Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}} |
  Format-List | Out-File "$Lab\host-report.txt" -Append

"=== Processor ===" | Out-File "$Lab\host-report.txt" -Append
Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors,
    VirtualizationFirmwareEnabled |
  Format-List | Out-File "$Lab\host-report.txt" -Append

"=== Drives ===" | Out-File "$Lab\host-report.txt" -Append
Get-PSDrive -PSProvider FileSystem |
  Select-Object Name,
    @{Name="FreeGB";Expression={[math]::Round($_.Free / 1GB, 2)}} |
  Format-Table -AutoSize | Out-File "$Lab\host-report.txt" -Append

"=== WSL ===" | Out-File "$Lab\host-report.txt" -Append
wsl --status | Out-File "$Lab\host-report.txt" -Append
Get-Content "$Lab\host-report.txt"
```

Do not publish the full report publicly if it contains device-identifying or personal information. Summarise only non-sensitive results in your notes.

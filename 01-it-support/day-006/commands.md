# Day 6 Commands and Safe Checks

Today's lab is conceptual and inspection-based. Do not run VM creation, snapshot, clone, or restore commands because no hypervisor VM has been approved or installed on this 8 GB laptop.

## 1. Verify an ISO checksum (only if you already have an ISO)

In Windows PowerShell:
```powershell
Get-FileHash "C:\path\to\your-image.iso" -Algorithm SHA256
```
Compare the resulting hash with the official checksum published by the OS vendor. Replace the example path with your actual file path. Do not download an ISO solely for today's exercise.

## 2. Check host free disk space

```powershell
Get-PSDrive -PSProvider FileSystem |
  Select-Object Name,
    @{Name="FreeGB";Expression={[math]::Round($_.Free / 1GB, 2)}}
```

## 3. Check WSL state

```powershell
wsl --status
wsl --list --verbose
```

## 4. Create a local planning note

```powershell
$Lab = Join-Path $HOME "day6-vm-recovery-plan"
New-Item -ItemType Directory -Force -Path $Lab | Out-Null
@"
Day 6 - VM lifecycle and recovery plan
VM purpose: practice Linux administration
Pre-change check: confirm owner, health, free storage and backup
Rollback point: short-term snapshot where appropriate
Recovery copy: separate protected backup
Post-change test: OS boots and required services work
"@ | Set-Content "$Lab\recovery-plan.txt"
Get-Content "$Lab\recovery-plan.txt"
```

Do not include personal data, credentials, product keys, or device identifiers in the note.

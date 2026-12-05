# Week 1 Project — Command Reference

## Windows PowerShell

```powershell
Get-CimInstance Win32_OperatingSystem |
  Select-Object Caption, Version, OSArchitecture

Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors

Get-CimInstance Win32_ComputerSystem |
  Select-Object @{Name="InstalledRAM_GB";Expression={[math]::Round($_.TotalPhysicalMemory / 1GB, 2)}}

Get-PSDrive -PSProvider FileSystem
wsl --status
wsl --list --verbose
```

## Ubuntu / WSL

```bash
pwd
whoami
uname -a
uname -r
cat /etc/os-release
ls -lah
free -h
df -h
lsblk
ps aux | head
```

## Files and permissions

```bash
mkdir -p ~/week1-it-inventory
touch ~/week1-it-inventory/notes.txt
cp ~/week1-it-inventory/notes.txt ~/week1-it-inventory/notes-copy.txt
mv ~/week1-it-inventory/notes-copy.txt ~/week1-it-inventory/notes-backup.txt
chmod 600 ~/week1-it-inventory/notes.txt
```

Run Linux commands inside Ubuntu/WSL and PowerShell commands inside Windows PowerShell. Avoid copying raw system reports into a public repository.

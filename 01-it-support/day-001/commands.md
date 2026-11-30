# Day 001 — Windows PowerShell and Linux Commands

Use the Windows commands in PowerShell. Use the Linux commands inside Ubuntu/WSL, not PowerShell.

## Part A — Windows inspection (PowerShell)

### CPU details
```powershell
Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

### Computer manufacturer, model and memory total
```powershell
Get-CimInstance Win32_ComputerSystem |
  Select-Object Manufacturer, Model, TotalPhysicalMemory
```

### Windows edition and version
```powershell
Get-CimInstance Win32_OperatingSystem |
  Select-Object Caption, Version, OSArchitecture
```

### Physical disks (if supported by the device/driver)
```powershell
Get-PhysicalDisk |
  Select-Object FriendlyName, MediaType, Size, HealthStatus
```

### Installed memory modules
```powershell
Get-CimInstance Win32_PhysicalMemory |
  Select-Object Manufacturer, Capacity, Speed
```

### Useful graphical tools
- `msinfo32` — System Information.
- Task Manager → Performance — CPU, memory, disk and GPU.
- `dxdiag` — DirectX and graphics information.

Some command output may contain device-specific details. Do not publish serial numbers, IDs, usernames or sensitive network information.

## Part B — Install/open Ubuntu with WSL2

Open PowerShell as Administrator and run:
```powershell
wsl --install -d Ubuntu
```
Restart Windows if prompted. Open Ubuntu from the Start menu and create a Linux username/password if asked. Password characters may not appear while typing; this is normal.

If Ubuntu is already installed, open it from the Start menu. Check WSL distributions with:
```powershell
wsl --list --verbose
```

Inside Ubuntu, update package information:
```bash
sudo apt update
```
Optionally install available upgrades:
```bash
sudo apt upgrade -y
```

## Part C — Basic Linux commands (run inside Ubuntu)

```bash
pwd
whoami
uname -a
ls
ls -l
cd ~
mkdir -p linux-notes
cd linux-notes
touch introduction.txt
echo "Day 1 - My Linux Introduction" > introduction.txt
cat introduction.txt
```

Expected file content:
```text
Day 1 - My Linux Introduction
```

## Part D — File permissions (run inside ~/linux-notes)

```bash
chmod 600 introduction.txt
ls -l introduction.txt
```

Expected permission string:
```text
-rw-------
```

You can also run the command from your home directory:
```bash
chmod 600 ~/linux-notes/introduction.txt
ls -l ~/linux-notes/introduction.txt
```

## Troubleshooting the chmod path
If you see “No such file or directory”, check your current directory and file:
```bash
pwd
ls -l
cd ~/linux-notes
ls -l introduction.txt
chmod 600 introduction.txt
```

## Safety
- Do not run Linux commands in PowerShell unless they are explicitly WSL commands.
- Never publish passwords, API keys, private SSH keys, recovery keys or `.env` files.
- Do not run destructive disk, partition or firmware commands during this introductory lab.

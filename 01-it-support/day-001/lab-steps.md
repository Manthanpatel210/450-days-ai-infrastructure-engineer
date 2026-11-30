# Day 001 Lab — Windows Hardware Inspection and Linux Introduction

**Time budget:** 60 minutes total  
**Tools:** Windows 11, PowerShell, Ubuntu through WSL2 (or an existing Ubuntu installation).

## Goal
Identify the computer's main hardware and OS details, then open Linux, practise basic terminal commands, create a file and set safe permissions.

## Part A — Windows hardware inspection (15 minutes)

1. Press `Ctrl + Shift + Esc` to open Task Manager.
2. Select **Performance**.
3. Inspect CPU, Memory, Disk and GPU (if shown).
4. Press `Windows + R`, enter `msinfo32`, and press Enter.
5. Find the OS name/version, system manufacturer/model, processor and installed physical memory.
6. Run the PowerShell inspection commands in [commands.md](commands.md).
7. Record general technical results only. Do not publish serial numbers or unique identifiers.

## Part B — Open/install Ubuntu with WSL2 (25 minutes)

1. Open PowerShell as Administrator.
2. Run `wsl --install -d Ubuntu`.
3. If Windows asks for a restart, restart and continue.
4. Open Ubuntu from the Start menu.
5. Create a Linux username and password if prompted. Keep the password private; terminal password input may show no characters.
6. In Ubuntu, run `sudo apt update`.
7. Run `sudo apt upgrade -y` if time and network access allow.
8. If Ubuntu is already installed, open it and continue; do not reinstall unnecessarily.

If WSL installation is unavailable or blocked, do not change BIOS or security settings. Record the exact error and ask for help.

## Part C — Basic Linux terminal practice (10 minutes)

Inside Ubuntu, run each command and explain what it does:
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

## Part D — Linux permissions (10 minutes)

Make sure the terminal is inside `~/linux-notes`:
```bash
pwd
ls -l introduction.txt
chmod 600 introduction.txt
ls -l introduction.txt
```

Expected permission string:
```text
-rw-------
```

Alternative from any directory:
```bash
chmod 600 ~/linux-notes/introduction.txt
```

Meaning:
- Owner: read and write.
- Group: no permissions.
- Others: no permissions.

## Record your observations
- CPU:
- Number of cores / logical processors:
- Installed RAM:
- GPU:
- Main storage type/capacity:
- Windows edition:
- Ubuntu/WSL installed and opened?:
- Output of `whoami` (do not include any sensitive account information):
- Output/meaning of `ls -l introduction.txt`:
- One thing I learned:

## Success criteria
The lab is complete when you can explain CPU, RAM, storage, motherboard, GPU and operating system; locate basic hardware details in Windows; run basic Linux commands; create the sample file; and verify the `chmod 600` permissions.

## Security and privacy
- Keep passwords private.
- Do not upload terminal screenshots showing usernames if you prefer to keep them private, hostnames, serial numbers, IDs or network details.
- Never upload credentials, private keys, recovery keys or `.env` files.
- Do not modify partitions, firmware or security settings during this lab.

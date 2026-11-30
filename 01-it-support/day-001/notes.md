# Day 001 Notes — Computer Hardware, Windows and Linux

## 1. Computer hardware
Hardware means the physical components of a computer.

| Component | Main purpose |
|---|---|
| CPU | Executes instructions and performs general-purpose processing. |
| RAM | Temporarily holds data and programs currently in use; it is volatile. |
| SSD/HDD | Stores the operating system, applications and files persistently. |
| Motherboard | Connects components and allows them to communicate. |
| GPU | Processes graphics and parallel computations. |
| Power supply/battery | Supplies electrical power. |
| Cooling system | Removes heat from components. |
| Network adapter (NIC) | Connects the computer to a network. |

## 2. RAM versus storage
- RAM is fast working memory used while programs run. Its contents are normally lost when power is removed.
- SSD/HDD storage keeps files when the computer is turned off.
- More RAM can help when many applications or virtual machines run, but RAM does not replace storage.

## 3. Software and operating systems
- Hardware is the physical equipment.
- Software is the set of programs and instructions.
- An operating system manages hardware and provides services to applications.

Operating-system responsibilities include process scheduling, memory management, filesystems, device drivers, user accounts, permissions, networking and security.

Examples: Windows, Linux distributions and macOS.

## 4. Windows inspection tools
- Task Manager → Performance: CPU, Memory, Disk and GPU overview.
- `msinfo32`: System Information.
- PowerShell: command-line system inspection.
- `dxdiag`: DirectX and graphics diagnostics.

## 5. Linux introduction
Linux is an open-source kernel. A Linux distribution combines the kernel with utilities and software to provide a complete operating system.

Linux is widely used for servers, cloud workloads, containers, automation and AI/ML infrastructure.

Key terms:
- **Kernel:** Core part of the operating system that manages hardware and system resources.
- **Terminal:** Text interface used to interact with a system.
- **Shell:** Program that interprets commands, such as Bash.
- **Distribution:** Packaged Linux operating system, such as Ubuntu.
- **Filesystem:** Structure used to organise and access files.
- **Process:** A running instance of a program.
- **Boot:** Process of starting a computer and loading its operating system.
- **Driver:** Software that lets the OS communicate with a hardware device.

## 6. Linux commands practised
- `pwd`: print current working directory.
- `whoami`: display current user.
- `uname -a`: display kernel/system information.
- `ls`: list directory contents.
- `ls -l`: list details including permissions.
- `cd ~`: change to the user's home directory.
- `mkdir -p`: create a directory, including missing parent directories.
- `touch`: create an empty file or update its timestamp.
- `cat`: display file contents.
- `chmod`: change file permissions.

## 7. Linux permissions
Linux permissions are shown for three classes: owner, group and others.

| Permission | Numeric value |
|---|---:|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

Examples:
- 7 = read + write + execute.
- 6 = read + write.
- 5 = read + execute.
- 4 = read only.

`chmod 600 introduction.txt` gives the owner read/write permission and gives group and others no permission. A typical `ls -l` display is `-rw-------`.

## 8. My system
Record only non-sensitive technical details; verify values on the device rather than guessing:
- Device model: HP Victus 15-fb1xxx
- Processor family: AMD Ryzen 5 7535HS
- Operating system: Windows 11 Home Single Language
- Installed memory: verify on the device
- Storage type/capacity: verify on the device
- GPU: verify on the device

Do not record or publish serial numbers, device IDs, passwords or recovery keys.

## 9. Reflection — complete after the lab
- Which component was easiest to understand?
- Which component needs more revision?
- What did I discover about my computer?
- What does `chmod 600` protect against?
- Which command do I need to practise again?

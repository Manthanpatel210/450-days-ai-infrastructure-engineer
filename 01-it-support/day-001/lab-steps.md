# Day 001 Lab — Inspect a Windows Computer

## Goal
Identify the computer's main hardware and operating-system details using built-in Windows tools.

## Part A — System Information
1. Press `Windows + R`.
2. Enter `msinfo32` and press Enter.
3. Find the OS name/version, system manufacturer/model, processor, and installed physical memory.
4. Record only general technical details in your notes.
5. Do not publish serial numbers or unique identifiers.

## Part B — Task Manager
1. Press `Ctrl + Shift + Esc`.
2. Select **Performance**.
3. Open CPU, Memory, Disk, and GPU in turn.
4. Note the CPU model and core information, memory capacity, storage type if shown, and GPU name.
5. Take screenshots only if they do not expose personal information.

## Part C — PowerShell
1. Open PowerShell.
2. Run the commands listed in [commands.md](commands.md).
3. Read the output and identify what each command reports.
4. Do not run commands that change system settings.

## Part D — DirectX Diagnostic
1. Press `Windows + R`.
2. Enter `dxdiag`.
3. Review the System and Display tabs.
4. Close the tool when finished.

## Part E — Disk Management (read-only)
1. Press `Windows + X`.
2. Select **Disk Management**.
3. Observe the disk and partition layout.
4. Do not initialize, format, delete, shrink, or extend any partition.

## Record your observations
- CPU:
- Number of cores / logical processors:
- Installed RAM:
- GPU:
- Main storage capacity and type:
- Windows edition:
- One thing you learned:

## Success criteria
The lab is complete when you can explain the purpose of CPU, RAM, storage, motherboard, GPU, and operating system, and can locate their basic details in Windows.

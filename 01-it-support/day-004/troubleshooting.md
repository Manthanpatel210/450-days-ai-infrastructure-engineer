# Day 4 Troubleshooting — Virtualization Inspection

## 1. `VirtualizationFirmwareEnabled` is blank or missing

Some firmware, drivers or Windows configurations may not expose this property as expected.

- Check Task Manager → Performance → CPU → Virtualization.
- Record the exact result.
- Do not assume virtualization is enabled or disabled based on a missing value.

## 2. `HypervisorPresent` reports True

This indicates Windows detects a hypervisor. WSL2 and other Windows virtualization features may use the Windows hypervisor platform.

It does not mean that you have created a separate VirtualBox VM.

## 3. `wsl --status` reports an error

Check that WSL is installed and that you are running the command in Windows PowerShell or Command Prompt, not inside Ubuntu.

Share the exact error before changing Windows features.

## 4. `wsl --list --verbose` shows no distributions

It may mean no Linux distribution is currently registered, or WSL setup is incomplete. Do not reinstall or reset WSL as part of today's exercise. Share the exact output first.

## 5. PowerShell says access is denied

Today's inspection commands should normally run in a standard PowerShell session. Do not elevate privileges unless a specific, trusted instruction requires it.

## 6. Computer feels slow or memory is heavily used

Do not start an additional VM. Close unnecessary applications normally and inspect Task Manager memory usage. A VM consumes host resources in addition to the host OS and its applications.

## 7. Confusion about snapshots and backups

A snapshot captures a VM's state at a point in time and can help revert changes. It usually depends on the original VM files and storage chain. A separate backup is an independent recovery copy. Do not treat a snapshot as your only backup.

## Safety reminder

Do not change BIOS/UEFI settings, enable Windows hypervisor features, install competing hypervisors or change network modes during this lesson. Ask before making host-level changes.

## When requesting help, provide

- Exact command used.
- Full error message.
- Whether the command ran in PowerShell or Ubuntu.
- Relevant output with private information removed.

Never share passwords, product keys, private keys or access tokens.

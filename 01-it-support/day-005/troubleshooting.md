# Day 5 Troubleshooting — VM Planning

## PowerShell says a command is not recognised
- Confirm you are in Windows PowerShell, not the Ubuntu shell.
- Use Windows 10/11 PowerShell with the built-in CIM cmdlets.
- For WSL checks, run `wsl --status` from PowerShell.

## VirtualizationFirmwareEnabled is blank or False
- The property may be unavailable or virtualization may be disabled in firmware.
- Compare with Task Manager → Performance → CPU → Virtualization.
- Do not change BIOS/UEFI settings today. Record the status and ask before changing firmware settings.

## HypervisorPresent differs from firmware status
- These are different checks. Firmware support being enabled does not mean a Windows hypervisor is currently active.
- WSL2 and Windows virtualization components can affect the host hypervisor state.
- Do not disable Windows features to try to make the values match.

## Free RAM is much lower than installed RAM
- Windows, browser tabs, background applications, and WSL consume memory.
- Installed RAM is not the same as memory currently available for a new guest.
- Close unnecessary apps only if appropriate; do not force-stop unknown processes.

## Not enough free disk space
- A dynamic virtual disk grows as the guest writes data; it still needs host disk space.
- Do not create a disk whose maximum size could fill the host drive.
- Keep additional space for Windows updates, applications, and normal files.

## Confusion about NAT, bridged, and host-only
- NAT: guest outbound connectivity through the host.
- Bridged: guest joins the physical LAN as another device.
- Host-only: isolated host/guest lab network by default.
- Exact behaviour depends on the hypervisor.

## Snapshot mistaken for backup
- A snapshot is usually linked to the original VM disk and can grow over time.
- Keep independent backups of important VM files and data.

## Stop and ask for help if
- Windows reports memory pressure or becomes unstable.
- Virtualization status is unclear and firmware changes seem necessary.
- You are unsure whether a network mode exposes the guest to a public or corporate network.

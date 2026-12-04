# Day 6 Troubleshooting — VM Lifecycle and Recovery

## VM does not shut down cleanly
- Check whether the guest OS is responding.
- Prefer the guest's normal shutdown command or menu.
- Use a forced power-off only when necessary and understand the risk of filesystem/data corruption.

## Snapshot creation fails
- Check available host storage.
- Check whether the VM is in a supported state for the hypervisor's snapshot feature.
- Check snapshot-chain and disk health.
- Do not delete virtual disk or snapshot files manually.

## Snapshot storage keeps growing
- Guest writes may accumulate in differencing files.
- Review the hypervisor's snapshot manager and documented merge/delete process.
- Do not remove snapshot files directly from File Explorer.

## Clone boots with a network conflict
- Check for duplicate IP addresses, hostnames, or machine identities.
- Isolate the clone from production networks until identity and network settings are reviewed.
- Follow the OS and hypervisor vendor guidance for preparing cloned systems.

## Backup exists but restore fails
- Check backup integrity, permissions, encryption keys, and compatibility.
- Confirm the backup includes required VM configuration and data.
- Review the backup method for application consistency.
- Test backups regularly in an isolated environment.

## ISO checksum does not match
- Do not use the image.
- Download again only from the official vendor source.
- Compare the hash using the vendor's published algorithm and value.

## Important warning
Do not manually delete, rename, or move VM disk files, snapshot files, or clone parent disks. Use the hypervisor's supported management interface and documented recovery procedures.

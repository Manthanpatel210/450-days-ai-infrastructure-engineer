# Day 6 Notes — VM Lifecycle, Snapshots, Cloning and Recovery

## 1. Common VM lifecycle states

Names vary between hypervisors, but common states include:

- **Powered off:** The guest is not running.
- **Running:** The guest OS is executing.
- **Paused:** Execution is temporarily stopped while the VM remains in memory.
- **Saved / suspended:** The VM's state is saved so it can resume later; exact implementation varies.
- **Shutting down:** The guest OS is being asked to close services and stop cleanly.

Prefer a guest operating-system shutdown over abruptly powering off a VM. Abrupt power-off is similar to pulling the power cable from a physical computer and can cause data loss or filesystem damage.

## 2. Snapshot

A snapshot captures a VM's state at a particular point, often including disk state and optionally memory/device state depending on the hypervisor and snapshot type.

Useful for:
- A short-term rollback point before software updates or configuration changes.
- Testing a change and reverting if it fails.
- Returning a lab VM to a known state.

Limitations:
- Snapshots can consume additional storage.
- Long snapshot chains can complicate management and affect performance.
- A snapshot commonly depends on the original virtual disk and related files.
- It is not an independent backup.

## 3. Clone

A clone is a copy of a VM.

- **Full clone:** A more independent copy of the source VM's virtual disks and configuration.
- **Linked clone:** Uses a parent/base disk and stores differences separately. It saves space but depends on the parent disk.

Clones are useful for repeatable labs, testing, and creating similar environments. Be careful with duplicate machine identities, hostnames, IP addresses, and credentials when starting cloned systems on the same network.

## 4. Backup

A backup is a separate recovery copy of important VM data, such as virtual disks and configuration, created using a suitable and consistent backup method.

Good backup practice:
- Keep copies separate from the original VM.
- Protect backups with access controls and encryption where appropriate.
- Use a retention policy.
- Test restoration periodically.
- Consider application consistency and database write activity.

## 5. Snapshot vs clone vs backup

| Feature | Snapshot | Clone | Backup |
|---|---|---|---|
| Main purpose | Short-term rollback | Create another VM | Recovery after loss or corruption |
| Independent copy? | Usually no | Full clone can be | Yes, if stored separately |
| Typical use | Before a risky change | Test or duplicate environment | Disaster recovery |
| Replaces backup? | No | Not automatically | It is the recovery copy |

## 6. Safe change workflow

1. Confirm the VM and its owner/purpose.
2. Check free storage and current health.
3. Ensure a valid backup exists for important data.
4. Take a snapshot if it is appropriate for short-term rollback.
5. Make one controlled change.
6. Test the guest OS and application.
7. Keep or remove the snapshot according to the change policy.
8. Record the result and verify the backup/restore plan.

Do not keep snapshots forever as a substitute for backups.

## 7. Example

Before updating a lab server, an administrator confirms a separate backup exists, takes a short-term snapshot, applies the update, checks that services start correctly, and then removes the temporary snapshot according to policy. If the update fails, the administrator can use the approved rollback process and investigate.

## 8. Key takeaway

Snapshots help with short-term rollback, clones create additional VM instances, and backups support recovery. They solve different problems and should not be confused.

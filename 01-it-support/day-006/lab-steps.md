# Day 6 Lab — VM Lifecycle and Recovery Planning

**Duration:** 60 minutes  
**Environment:** Windows PowerShell and written notes  
**Mode:** Planning and inspection only. Do not install VirtualBox/VMware, create a VM, or change BIOS/UEFI settings.

## Part A — Review lifecycle states (10 minutes)

Write a simple definition for:
1. Powered off
2. Running
3. Paused
4. Saved/suspended
5. Guest OS shutdown

Explain why a clean shutdown is safer than abruptly powering off a guest.

## Part B — Compare recovery methods (15 minutes)

Create a three-column comparison in your notes:

| Snapshot | Clone | Backup |
|---|---|---|
| Short-term rollback point | Copy of a VM | Separate recovery copy |
| Usually depends on source VM files | Full or linked | Stored separately |
| Not a backup | Not automatically a backup | Used for recovery |

Add one practical example for each.

## Part C — Draw a safe change workflow (15 minutes)

Write these steps in order:
1. Confirm the VM's purpose and owner.
2. Check VM health and host storage.
3. Confirm a separate backup exists.
4. Take a short-term snapshot if suitable.
5. Apply one controlled change.
6. Test OS boot and application/service health.
7. Keep or remove the snapshot according to policy.
8. Record the result and verify recovery readiness.

Explain where you would go if the change failed.

## Part D — Host and file integrity checks (10 minutes)

1. Run the free disk space command in [commands.md](commands.md).
2. Run `wsl --status` and `wsl --list --verbose`.
3. If you already have a trusted OS ISO, optionally calculate its SHA256 hash. Do not download one just for this lab.
4. Save the local recovery-plan note.

## Part E — Explain your design (10 minutes)

Answer in writing:
- Why is a snapshot not a backup?
- When is a full clone useful?
- What risk does a linked clone introduce?
- Why should a restore be tested?

## Expected result

You can describe VM lifecycle states and confidently distinguish snapshot, clone, and backup. You have a written recovery workflow and a local planning note.

## Safety stop

Do not create or start a VM today. Your laptop has 8 GB RAM, and we must review actual free memory and storage before deciding whether a guest can run safely.

# Day 9 Lab — Linux Permissions and Ownership

## Environment
Existing Ubuntu WSL on Windows 11. No new VM or software installation required.

## Part A — Inspect ownership (10 minutes)
1. Run `whoami` and `groups`.
2. Create `~/day9-permissions-lab`.
3. Create `report.txt`.
4. Inspect with `ls -l` and `stat`.
5. Identify owner, group and permissions.

## Part B — Numeric modes (15 minutes)
1. Set mode 644 and verify with stat.
2. Set mode 600 and verify again.
3. Explain what access each category receives.

## Part C — Symbolic modes (15 minutes)
1. Add owner execute using `chmod u+x report.txt`.
2. Remove group write using `chmod g-w report.txt`.
3. Remove others read using `chmod o-r report.txt`.
4. Inspect after each change.
5. Restore mode 640.

## Part D — Umask (20 minutes)
1. Run `umask` and record the result.
2. Create a new file and directory.
3. Inspect their permissions using stat.
4. Explain how umask affects new items and why the actual result can vary.

## Evidence to record
- Current username and group names (do not publish sensitive account details).
- Before/after permissions for report.txt.
- Numeric and symbolic modes.
- Current umask and observed default file/directory permissions.
- One troubleshooting issue, if encountered.

## Safety
Do not alter system directories, use chmod 777, change system ownership, or run unnecessary sudo commands.

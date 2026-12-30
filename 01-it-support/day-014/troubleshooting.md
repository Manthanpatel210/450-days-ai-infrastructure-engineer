# Day 14 Troubleshooting — systemd

## systemctl: System has not been booted with systemd
**Meaning:** The current WSL environment may not use systemd as PID 1.
**Check:**
```bash
ps -p 1 -o comm=
``
Stop the lab's systemctl steps and report the output. Do not modify WSL configuration as part of this exercise.

## Failed to connect to bus
**Possible cause:** systemd or its system bus is not available in this environment.
Check PID 1 and report the exact error. Do not assume the service itself is broken.

## Unit could not be found
**Possible cause:** The service unit is not installed or the unit name is incorrect.
Inspect available units:
```bash
systemctl list-unit-files --type=service --no-pager
``
Do not install packages unless the lab specifically requires it.

## Service is inactive
Inactive does not automatically mean broken. Check whether the service is expected to run, inspect its status and logs, and understand its role.

## Service is disabled
Disabled means it is not configured for automatic startup. It does not necessarily mean the service cannot be started manually.

## Permission or access issue
Some service operations require elevated privileges. Today's lab is read-only; do not add sudo or change service state just to bypass an error.

## Operational safety
Do not restart SSH or networking over a remote connection without an alternate access path. Capture exact errors, inspect logs and dependencies, and plan recovery before changes.

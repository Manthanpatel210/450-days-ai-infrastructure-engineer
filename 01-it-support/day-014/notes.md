# Day 14 Notes — Linux Services & systemd

## What is a service?
A service is a background program that provides a system or application function, such as remote access, scheduling or web serving.

## What is systemd?
systemd is a system and service manager used by many Linux distributions. It manages services and other units.

## What is systemctl?
systemctl is the command-line tool used to inspect and control systemd units.

## Important distinctions
- **Active:** The service is currently running or otherwise active.
- **Enabled:** The service is configured to start automatically at boot.
- A service can be active but disabled.
- A service can be enabled but currently inactive.

## Common operations
- start: start now
- stop: stop now
- restart: restart now
- enable: configure automatic startup
- disable: remove automatic startup configuration
- enable --now: enable and start

## Essential commands
| Command | Purpose |
|---|---|
| `systemctl status SERVICE` | Inspect service state and recent details |
| `systemctl is-active SERVICE` | Check active state |
| `systemctl is-enabled SERVICE` | Check boot enablement |
| `systemctl list-units --type=service` | List loaded service units |
| `systemctl list-unit-files --type=service` | List installed unit files |
| `journalctl -u SERVICE` | Read logs for a service |
| `journalctl -u SERVICE -n 20 --no-pager` | Show latest 20 log entries |

## Safe troubleshooting sequence
1. Confirm the system uses systemd.
2. Identify the correct service name.
3. Inspect status.
4. Check active and enabled states separately.
5. Read logs.
6. Check related configuration, ports, dependencies and recent changes.
7. Plan a safe change only after understanding impact and recovery.

## WSL note
WSL2 supports systemd when configured/enabled, but not every installation or session behaves like a conventional server. Check PID 1 first. If PID 1 is not systemd, do not attempt systemctl service-management changes in this lab.

## Security
Service changes can affect remote access, network connectivity and application availability. Treat stop/restart/enable/disable as operational changes requiring a reason and recovery plan.

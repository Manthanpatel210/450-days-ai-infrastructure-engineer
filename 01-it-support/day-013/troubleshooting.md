# Day 13 Troubleshooting — Linux Package Management

## 1. Could not get lock / package manager is locked
**Possible reason:** Another APT or dpkg operation is running.

**Check:**
```bash
ps aux | grep -E 'apt|dpkg'
```
Wait for a legitimate package operation to finish. Do not delete lock files or kill package processes just to bypass the lock.

## 2. Temporary failure resolving a repository
**Possible reason:** Network or DNS connectivity problem.

**Check:**
```bash
getent hosts archive.ubuntu.com
```
Check WSL network connectivity and DNS before retrying. Record the exact error.

## 3. Unable to locate package
**Possible reasons:** Package indexes are stale, package name is incorrect, or the configured repositories do not provide it.

**Check:**
```bash
sudo apt update
apt search package-name
apt-cache policy package-name
```
Replace `package-name` with the actual package.

## 4. Permission denied
**Possible reason:** An administrative operation was attempted without required privileges.

Use `sudo` only for a command that genuinely requires administrator permissions. Do not run an entire terminal session as root.

## 5. Unmet dependencies or interrupted dpkg operation
Stop and capture the full error. Do not repeatedly run random repair commands.

For diagnosis, inspect:
```bash
sudo dpkg --audit
apt --fix-broken --simulate install
```
The simulation helps inspect a proposed repair. Ask for review before applying a repair that changes packages.

## 6. Command not found after installation
Check:
```bash
dpkg -s package-name
dpkg -L package-name
command -v executable-name
```
Package names and executable names are not always identical.

## Troubleshooting discipline
Capture the exact error, identify the relevant layer, form one hypothesis, test it safely and record the result. Never conceal errors by reporting only the final successful command.

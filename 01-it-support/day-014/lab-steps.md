# Day 14 Practical Lab — Linux Services & systemd

## Objective
Inspect Linux service state and logs safely without changing service configuration.

## Step 1 — Verify systemd
```bash
ps -p 1 -o comm=
systemctl --version
```
If PID 1 is not systemd or systemctl cannot connect to the system bus, stop and report the output. Do not change WSL configuration.

## Step 2 — List loaded services
```bash
systemctl list-units --type=service --no-pager
```

## Step 3 — List service unit files
```bash
systemctl list-unit-files --type=service --no-pager
```
Compare the two outputs.

## Step 4 — Inspect cron if present
```bash
systemctl status cron
systemctl is-active cron
systemctl is-enabled cron
```
If cron is unavailable, record that fact. Do not install it for this exercise.

## Step 5 — Read logs
```bash
journalctl -u cron --no-pager -n 20
```
If the unit is unavailable or has no logs, record the exact result.

## Independent challenge — SSH investigation
Run read-only checks:
```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
journalctl -u ssh --no-pager -n 30
```
Answer:
1. Is the SSH service unit available?
2. Is it active?
3. Is it enabled?
4. What do the logs indicate?
5. What other checks would you perform before considering a restart?

Do not stop or restart SSH. This challenge is investigation-only.

## Evidence
Record PID 1 output, service list observations, service states, relevant log excerpts and your challenge answers. Redact personal identifiers.

## Completion criteria
Explain systemd and systemctl; distinguish active from enabled; interpret status/log output; complete the investigation without making service changes.

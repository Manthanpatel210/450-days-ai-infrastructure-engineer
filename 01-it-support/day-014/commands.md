# Day 14 Command Reference — systemd

Run inside Ubuntu WSL.

## Verify systemd
```bash
ps -p 1 -o comm=
systemctl --version
```

## List services
```bash
systemctl list-units --type=service --no-pager
systemctl list-unit-files --type=service --no-pager
```

## Inspect a service
```bash
systemctl status cron
systemctl is-active cron
systemctl is-enabled cron
```

## Inspect service logs
```bash
journalctl -u cron --no-pager -n 20
journalctl -u ssh --no-pager -n 30
```

## Operational commands — learn, do not execute in today's lab
```bash
sudo systemctl start SERVICE
sudo systemctl stop SERVICE
sudo systemctl restart SERVICE
sudo systemctl enable SERVICE
sudo systemctl disable SERVICE
sudo systemctl enable --now SERVICE
```

Replace SERVICE with a verified service name. Do not run these commands against SSH, networking or an unfamiliar service during this lab.

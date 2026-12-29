# Day 13 Command Reference — APT and dpkg

Run these commands inside the Ubuntu WSL terminal.

## Identify the environment
```bash
cat /etc/os-release
apt --version
dpkg --version
```

## Search and inspect
```bash
apt search htop
apt show htop
apt-cache policy htop
```

## Refresh package information
```bash
sudo apt update
```

## Install the lab utility only if it is not already installed
```bash
command -v htop
sudo apt install htop
```
If `command -v htop` prints a path, inspect and verify the existing installation instead of reinstalling.

## Verify
```bash
dpkg -s htop
dpkg -L htop
command -v htop
htop --version
```

Launch the interactive utility with:
```bash
htop
```
Press `q` to exit.

## Inspect installed package records
```bash
dpkg -l | grep -i htop
apt list --installed 2>/dev/null | grep -i htop
```

## Safe simulation for the independent challenge
```bash
apt show jq
apt-cache policy jq
sudo apt install --simulate jq
```
Simulation displays the proposed package actions without installing the package.

## Remember
- `apt update` refreshes package indexes.
- `apt upgrade` upgrades installed packages; it is not part of today's lab.
- `apt remove` removes software; do not remove packages during this lab.
- Read commands and proposed changes before using `sudo`.

# Day 9 Commands — Permissions and Ownership

Run in Ubuntu WSL. Keep all practice files under `~/day9-permissions-lab`.

## Inspect identity and file ownership
```bash
whoami
groups
mkdir -p ~/day9-permissions-lab
cd ~/day9-permissions-lab
touch report.txt
ls -l report.txt
stat report.txt
```

## Numeric permissions
```bash
chmod 644 report.txt
stat -c "%A %a %U %G %n" report.txt
chmod 600 report.txt
stat -c "%A %a %U %G %n" report.txt
```

Expected modes: 644 gives `-rw-r--r--`; 600 gives `-rw-------`.

## Symbolic permissions
```bash
chmod u+x report.txt
ls -l report.txt
chmod g-w report.txt
ls -l report.txt
chmod o-r report.txt
ls -l report.txt
chmod 640 report.txt
```

## Umask experiment
```bash
umask
touch file-default.txt
mkdir directory-default
stat -c "%a %n" file-default.txt
stat -c "%a %n" directory-default
```

## Reference commands (understand; do not change system ownership in this lab)
```bash
chown username FILE
chgrp groupname FILE
```

Do not use chmod 777, change permissions on system paths, or run ownership changes with sudo for this exercise.

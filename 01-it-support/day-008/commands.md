# Day 8 Commands — Linux Users and Filesystem

Run these in the existing Ubuntu WSL terminal.

## Identify account
```bash
whoami
id
groups
pwd
```

## Explore filesystem
```bash
ls /
ls /home
ls /etc
ls /var
ls /tmp
ls -ld /home
ls -ld /etc
ls -ld /var
ls -ld /tmp
```

## Create practice files
```bash
mkdir -p ~/day8-linux-lab/documents
cd ~/day8-linux-lab
touch documents/access-notes.txt
echo "Day 8 - Linux users and filesystem" > documents/access-notes.txt
cat documents/access-notes.txt
```

## Inspect and set permissions
```bash
ls -l documents/access-notes.txt
stat documents/access-notes.txt
chmod 640 documents/access-notes.txt
ls -l documents/access-notes.txt
stat -c "%A %a %n" documents/access-notes.txt
umask
```

Expected mode after chmod: `640` and symbolic permissions `-rw-r-----`. Owner/group labels may differ.

**Safety:** Do not run chmod on system paths. Do not use `chmod 777` as a shortcut. Do not publish sensitive account or host details.

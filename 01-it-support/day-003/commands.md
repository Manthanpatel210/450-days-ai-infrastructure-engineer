# Day 3 Command Reference — Linux System Inspection

Run these commands in Ubuntu/WSL. They are intended for inspection, not system modification.

## Get command help

```bash
man ls
ls --help
```

Press `q` to exit the manual page.

## Identify the kernel and distribution

```bash
uname -r
uname -a
cat /etc/os-release
```

## Inspect memory and storage

```bash
free -h
df -h
lsblk
```

Optional: inspect the size of your own practice directory:

```bash
du -sh ~/day3-linux-lab
```

## Inspect running processes

```bash
ps
ps aux | head
top
```

Press `q` to exit `top`. Do not use `kill` or `killall` in this exercise.

## Search and count text

```bash
grep "PRETTY_NAME" /etc/os-release
wc -l /etc/os-release
head -n 5 /etc/os-release
tail -n 5 /etc/os-release
```

## Save a small diagnostic report

```bash
mkdir -p ~/day3-linux-lab
uname -r > ~/day3-linux-lab/system-report.txt
cat /etc/os-release >> ~/day3-linux-lab/system-report.txt
free -h >> ~/day3-linux-lab/system-report.txt
df -h >> ~/day3-linux-lab/system-report.txt
```

Read and search the report:

```bash
cat ~/day3-linux-lab/system-report.txt
grep "PRETTY_NAME" ~/day3-linux-lab/system-report.txt
wc -l ~/day3-linux-lab/system-report.txt
```

## Verify the report exists

```bash
ls -lh ~/day3-linux-lab
```

Remember:
- `>` overwrites a file.
- `>>` appends to a file.
- `|` pipes output into another command.
- `head` and `tail` display the beginning and end of text.

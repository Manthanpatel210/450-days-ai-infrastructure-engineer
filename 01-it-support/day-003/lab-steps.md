# Day 3 Hands-On Lab — Inspect a Linux System

**Environment:** Ubuntu on WSL2  
**Estimated time:** 60 minutes  
**Goal:** Identify your Linux environment, inspect memory/storage/processes and save a small diagnostic report.

> Run these commands in Ubuntu, not Windows PowerShell. The commands in this lab are for inspection and practice; do not stop processes or change system settings.

## Part A — Find command documentation (10 minutes)

Run:

```bash
ls --help
man ls
```

Read the manual page briefly. Press `q` to exit. Explain the difference between a short help summary and a manual page.

## Part B — Identify Linux (10 minutes)

Run:

```bash
uname -r
uname -a
cat /etc/os-release
```

Record:
- Distribution name.
- Distribution version.
- Kernel release.

Do not confuse the Linux distribution version with the kernel release.

## Part C — Inspect memory and storage (15 minutes)

Run:

```bash
free -h
df -h
lsblk
```

In your notes, explain:
- How much memory is shown as total.
- Which filesystem contains your Linux home directory.
- What the `df -h` columns mean.
- What devices or partitions `lsblk` lists.

WSL may display virtualised storage and memory information. That is expected; do not try to change the WSL disk configuration.

## Part D — Inspect running processes (10 minutes)

Run:

```bash
ps
ps aux | head
top
```

Press `q` to exit `top`.

Identify one process name and its PID from the output. Do not kill or modify any process.

## Part E — Create and inspect a report (10 minutes)

Run:

```bash
mkdir -p ~/day3-linux-lab
uname -r > ~/day3-linux-lab/system-report.txt
cat /etc/os-release >> ~/day3-linux-lab/system-report.txt
free -h >> ~/day3-linux-lab/system-report.txt
df -h >> ~/day3-linux-lab/system-report.txt
cat ~/day3-linux-lab/system-report.txt
```

Search and count:

```bash
grep "PRETTY_NAME" ~/day3-linux-lab/system-report.txt
wc -l ~/day3-linux-lab/system-report.txt
ls -lh ~/day3-linux-lab
```

## Part F — Verify and capture evidence (5 minutes)

Take genuine screenshots of:
- Distribution and kernel output.
- Memory and filesystem output.
- Process listing.
- Report file and successful `grep` output.

Before sharing, check screenshots for usernames, hostnames, private paths or other information you do not want public. Never include credentials or secrets. Save approved images in this day's `screenshots/` folder.

## Lab questions

1. What distribution and version does your Ubuntu environment report?
2. What kernel release is running?
3. What is the difference between `free -h` and `df -h`?
4. What is a PID?
5. What is the difference between `ps` and `top`?
6. What did `grep` find?
7. How many lines are in your report?
8. What is the difference between `>` and `>>`?

## Success criteria

- You can locate command documentation.
- You can identify the distribution and kernel.
- You can explain memory versus filesystem storage.
- You can observe processes without changing them.
- You created and verified the diagnostic report.

Do not mark the lab complete until you have run and checked the commands yourself.

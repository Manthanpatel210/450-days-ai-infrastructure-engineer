# Day 3 Notes — Linux System Information and Process Inspection

## 1. Getting help

Linux commands often provide built-in documentation.

- `man COMMAND` opens the command's manual page. Press `q` to quit.
- `COMMAND --help` commonly prints a concise usage summary.
- `history` displays commands entered in the current shell history.

Read documentation before using unfamiliar flags. Not every command supports exactly the same help options.

## 2. Linux kernel and distribution

The **kernel** is the core of the operating system. It manages CPU scheduling, memory, devices and system calls.

- `uname -r` prints the running kernel release.
- `uname -a` prints broader kernel and system information.
- `cat /etc/os-release` displays Linux distribution identification information.

The kernel version and distribution version are different pieces of information.

## 3. Memory and storage

- `free -h` displays RAM and swap statistics in readable units.
- `df -h` displays filesystem capacity, used space and available space.
- `lsblk` lists block devices such as disks and partitions.
- `du -sh DIRECTORY` estimates the total space used by a directory.

**Important distinction:** `free` reports memory (RAM and swap); `df` reports filesystem storage capacity. They are not interchangeable.

## 4. Processes

A **process** is a running instance of a program. Each process has a process ID (PID).

- `ps` displays process information.
- `ps aux` displays a broader process snapshot on common Linux distributions.
- `top` shows a live, updating process view. Press `q` to quit.

Today's lab only observes processes. It does not require stopping or killing any process.

## 5. Searching and counting text

- `grep 'PATTERN' FILE` prints lines containing a matching pattern.
- `wc -l FILE` counts lines.
- `wc -w FILE` counts words.
- `head FILE` displays the beginning of a file.
- `tail FILE` displays the end of a file.

## 6. Output redirection

- `COMMAND > file.txt` sends standard output to a file, replacing its previous contents.
- `COMMAND >> file.txt` appends standard output to the end of a file.
- `COMMAND | grep PATTERN` sends one command's output to another command as input.

Be careful with `>`: it overwrites an existing file. Use the dedicated practice report file during this lesson.

## 7. Useful system-inspection commands

```bash
uname -r
cat /etc/os-release
free -h
df -h
lsblk
ps aux
```

These commands are useful for first-line Linux support and cloud-server troubleshooting.

## 8. Day 3 takeaways

A support engineer should be able to identify the operating system, inspect memory and storage, observe running processes and find reliable command documentation. These are foundational diagnostics before making any system change.

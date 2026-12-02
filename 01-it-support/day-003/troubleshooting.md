# Day 3 Troubleshooting — Linux System Inspection

## 1. `man: command not found`

Some minimal Linux environments may not include the manual-page utility or installed manual pages.

For this lesson, use the command's built-in help instead:

```bash
ls --help
```

Do not install extra packages unless your instructor asks you to.

## 2. `No such file or directory` for `/etc/os-release`

Confirm that you are running Ubuntu or another Linux environment, not PowerShell:

```bash
uname -a
pwd
```

If you are in Ubuntu and the file is unexpectedly missing, share the exact output before changing anything.

## 3. `free`, `df` or `lsblk` output looks different

Output varies by Linux distribution, WSL version and virtualised environment. Focus on what each command measures rather than expecting identical numbers or device names.

- `free -h`: memory and swap.
- `df -h`: mounted filesystem space.
- `lsblk`: block devices and partitions.

## 4. `grep` returns no result

Check the exact spelling and quote style:

```bash
grep "PRETTY_NAME" /etc/os-release
```

Linux is case-sensitive. `PRETTY_NAME` is not the same as `pretty_name`.

## 5. Report file contains only the last command

You may have used `>` more than once. The single greater-than operator overwrites the file.

Use `>>` when you want to append another command's output:

```bash
uname -r > ~/day3-linux-lab/system-report.txt
free -h >> ~/day3-linux-lab/system-report.txt
```

## 6. `top` does not return to the prompt

Press lowercase `q` to quit the interactive display.

## 7. `Permission denied`

Check that the report is being created under your own home directory:

```bash
whoami
pwd
ls -ld ~
```

Do not use `sudo` to bypass a permissions issue in this practice lab. Share the exact error first.

## Safety reminder

This lab is read-only apart from creating your own report file. Do not use `kill`, `killall`, `sudo`, or commands copied from an unknown source. Never publish reports or screenshots containing secrets or sensitive host details.

## When requesting help, provide

- Exact command entered.
- Full error text.
- Output of `pwd`.
- Whether you are using Ubuntu on WSL.
- Relevant output with any private details removed.

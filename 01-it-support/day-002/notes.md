# Day 2 Notes — Linux File System and Navigation

## 1. Linux filesystem overview

Linux organises files and directories under one top-level directory called the root directory: `/`. Other disks, partitions and devices are made accessible through directories in this filesystem tree.

| Directory | Common purpose |
|---|---|
| `/` | Top of the filesystem hierarchy |
| `/home` | Home directories for ordinary users |
| `/root` | Home directory of the root administrator |
| `/etc` | System-wide configuration files |
| `/var` | Variable data, including many logs and caches |
| `/var/log` | Common location for system and service logs |
| `/tmp` | Temporary files |
| `/usr` | Many user-space programs, libraries and shared data |
| `/bin` | Essential user command binaries; on many modern systems this may link into `/usr/bin` |

Do not edit system files just to practise navigation. Read-only inspection is enough for this lesson.

## 2. Home directory and root directory

- `/` means the root of the entire Linux filesystem.
- `~` is shorthand for the current user's home directory.
- `/home/username` is an example of an absolute path to a user's home directory.
- `.` means the current directory.
- `..` means the parent directory.

## 3. Absolute path vs relative path

**Absolute path:** begins at `/` and identifies a location from the filesystem root. Example: `/home/student/day2-linux-lab`.

**Relative path:** is interpreted from the current working directory. If the current directory is `/home/student`, then `day2-linux-lab/documents` refers to `/home/student/day2-linux-lab/documents`.

## 4. Navigation commands

- `pwd`: print the current working directory.
- `ls`: list directory entries.
- `ls -la`: include hidden entries and show detailed information.
- `cd DIRECTORY`: change to a directory.
- `cd ..`: move to the parent directory.
- `cd ~` or `cd`: return to the current user's home directory.

## 5. File and directory operations

- `mkdir NAME`: create a directory.
- `mkdir -p A/B`: create missing parent directories too.
- `touch FILE`: create an empty file if it does not exist; update its timestamp if it does.
- `cat FILE`: print a file's contents.
- `less FILE`: view a file page by page; press `q` to quit.
- `cp SOURCE DESTINATION`: copy a file.
- `mv SOURCE DESTINATION`: move or rename a file.
- `rm FILE`: remove a file. There is normally no recycle bin in a terminal deletion.

## 6. Operational safety

1. Run `pwd` before a file operation if you are unsure where you are.
2. Use `ls` to inspect the target directory.
3. Prefer explicit paths over ambiguous wildcards.
4. Practise deletion only on the disposable sample file you created.
5. Never use destructive commands against system directories.
6. Avoid `sudo` for ordinary home-directory practice.

## 7. Day 2 key takeaways

A Linux administrator must know where they are, understand the path they are using, and verify the target before changing it. Navigation and careful file handling are basic skills used in server support, cloud operations and DevOps.

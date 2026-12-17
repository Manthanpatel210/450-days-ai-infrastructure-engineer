# Day 8 Notes — Linux Users and Filesystem

## 1. Linux user accounts
Linux is a multi-user operating system. Accounts identify users and help control access to files and resources.

- Normal user: everyday account with limited privileges.
- Root: superuser with broad administrative privileges.
- Service account: account used by a system service or application.

## 2. Identity commands
- `whoami`: displays the effective username.
- `id`: displays user ID, primary group and supplementary groups.
- `groups`: displays group memberships.
- `pwd`: displays the current working directory.

## 3. Filesystem hierarchy
Linux uses one directory tree beginning at `/`.

- `/`: filesystem root.
- `/home`: regular users' home directories.
- `/root`: root user's home directory.
- `/etc`: system configuration.
- `/var`: variable data, including logs.
- `/tmp`: temporary files.
- `/usr`: user-space programs and shared resources.
- `/bin` and `/sbin`: essential utilities; on many modern distributions these may link into `/usr`.

## 4. Permissions
The basic permission symbols are:
- `r`: read
- `w`: write
- `x`: execute

Permission digits:
- 7 = read, write, execute
- 6 = read, write
- 5 = read, execute
- 4 = read only
- 0 = no permissions

For `640`: owner = read/write; group = read; others = no access.

## 5. Key commands
- `ls -l`: list files with permission details.
- `ls -ld DIRECTORY`: inspect a directory itself.
- `stat FILE`: display file metadata.
- `chmod 640 FILE`: set owner rw, group r, others none.
- `umask`: display the permission mask used when creating files.

## Security lessons
Use least privilege. Avoid unnecessary root access. Do not use `chmod 777` to bypass permission problems. Keep practice work in the user's home directory.

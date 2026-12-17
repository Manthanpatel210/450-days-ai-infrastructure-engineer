# Day 8 Troubleshooting

## Permission denied
- Confirm the file path with `pwd` and `ls -l`.
- Check the file owner and permission bits.
- Work inside `~/day8-linux-lab`.
- Do not automatically use sudo or chmod 777.

## No such file or directory
- Check the current directory with `pwd`.
- List the parent directory with `ls`.
- Create the practice directory with `mkdir -p ~/day8-linux-lab/documents`.
- Use the exact file name and path.

## chmod: cannot access file
- Confirm the file was created.
- Run `ls -l ~/day8-linux-lab/documents`.
- Change to the lab directory or use the full path.

## Unexpected permission output
- Re-run `stat -c "%A %a %n" FILE` using the actual file path.
- Confirm chmod was applied to the practice file, not a directory.
- Remember that owner/group names and file metadata vary by system.

## Safety
Never modify permissions on /etc, /usr, /var or other system directories for this exercise. Do not share /etc/shadow or credentials.

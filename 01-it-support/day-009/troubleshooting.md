# Day 9 Troubleshooting — Permissions and Ownership

## chmod: cannot access file
- Check current directory with `pwd`.
- List files with `ls -la`.
- Confirm the exact path and filename.
- Work inside `~/day9-permissions-lab`.

## Permission denied
- Inspect ownership and mode with `ls -l FILE` and `stat FILE`.
- Confirm you are changing only your own practice file.
- Do not automatically use sudo or chmod 777.

## Expected permission differs
- Verify with `stat -c "%A %a %n" FILE`.
- Check that the command targeted the intended file.
- Remember symbolic permission changes modify only the specified category and bit.

## Umask output differs from 0022
- Different systems and user sessions can have different umask values.
- Record the actual output rather than forcing a particular value.
- New files and directories can have different base creation modes.

## Ownership change fails
- Normal users generally cannot arbitrarily transfer file ownership.
- Do not attempt sudo ownership changes for this beginner lab.
- Learn the purpose of chown and chgrp conceptually.

## Safety
Never modify /etc, /usr, /var or other system paths for this exercise. Never upload credentials, password hashes or sensitive machine details.

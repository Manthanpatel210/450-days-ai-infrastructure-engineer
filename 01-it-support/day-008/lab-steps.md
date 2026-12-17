# Day 8 Lab — User Identity, Filesystem and Permissions

## Environment
Windows 11 + existing Ubuntu WSL. No additional VM is needed.

## Part A — Identify account (15 minutes)
1. Open Ubuntu.
2. Run `whoami`, `id`, `groups`, and `pwd`.
3. In your own words, explain what each command displays.

## Part B — Explore filesystem (15 minutes)
1. Run `ls /`, `ls /home`, `ls /etc`, `ls /var`, and `ls /tmp`.
2. Run `ls -ld` on /home, /etc, /var and /tmp.
3. Write one sentence describing the purpose of each directory.

## Part C — Create a practice file (15 minutes)
1. Create `~/day8-linux-lab/documents`.
2. Create `access-notes.txt` inside it.
3. Write a short Day 8 note and display it with `cat`.
4. Inspect it with `ls -l` and `stat`.

## Part D — Set permissions (15 minutes)
1. Run `chmod 640 documents/access-notes.txt`.
2. Verify with `ls -l` and `stat -c "%A %a %n" documents/access-notes.txt`.
3. Confirm that the numeric mode is 640 and symbolic mode is -rw-r-----.
4. Run `umask` and record the output.

## Evidence to record
- Commands successfully run.
- Expected versus actual permission output.
- One thing learned about Linux users.
- One thing learned about the filesystem.
- Any error and how it was resolved.

Do not upload raw host reports, personal identifiers, credentials, or password data.

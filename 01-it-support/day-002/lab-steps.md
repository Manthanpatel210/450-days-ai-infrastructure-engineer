# Day 2 Hands-On Lab — Navigate and Manage Files

**Environment:** Ubuntu on WSL2  
**Estimated lab time:** 60 minutes  
**Purpose:** Practise filesystem navigation and safe file operations in a disposable directory.

> Run the commands in the Ubuntu terminal, not Windows PowerShell.

## Part A — Confirm your environment (5 minutes)

1. Open Ubuntu.
2. Run:

```bash
whoami
pwd
uname -a
```

3. Confirm that you are in your Linux home directory. If not, run `cd ~` and then `pwd`.

## Part B — Explore the filesystem (10 minutes)

Run:

```bash
ls /
ls /home
ls /etc
ls /var/log
```

Write down what you think each directory is used for. Do not change or delete anything in these system directories.

## Part C — Practise paths (10 minutes)

Run each command and observe the output:

```bash
cd ~
pwd
mkdir -p day2-linux-lab/documents
cd day2-linux-lab
pwd
cd documents
pwd
cd ..
pwd
```

Explain in your own words why `cd ..` takes you to the parent directory.

## Part D — Create and read a file (10 minutes)

```bash
cd ~/day2-linux-lab
touch documents/linux-basics.txt
echo "Linux paths and file operations - Day 2" > documents/linux-basics.txt
cat documents/linux-basics.txt
less documents/linux-basics.txt
```

Press `q` to leave `less`.

## Part E — Copy, move and verify (15 minutes)

```bash
mkdir -p backup
cp documents/linux-basics.txt backup/linux-basics.txt
cat backup/linux-basics.txt
touch documents/rename-me.txt
mv documents/rename-me.txt documents/renamed-file.txt
ls -la documents
ls -la backup
```

Check that the original file still exists in `documents` and its copy exists in `backup`.

## Part F — Final verification and evidence (10 minutes)

Run:

```bash
cd ~/day2-linux-lab
find . -maxdepth 3 -type f -print
```

Expected files:

```text
./documents/linux-basics.txt
./documents/renamed-file.txt
./backup/linux-basics.txt
```

Take genuine screenshots showing:
- Your Ubuntu terminal and `pwd`.
- The directory listing of `documents` and `backup`.
- The final `find` output.

Before sharing screenshots, hide usernames or other personal details if you prefer, and ensure no credentials or private information are visible. Put approved screenshots in this day's `screenshots/` folder.

## Lab questions

1. What does `/` represent?
2. What does `~` represent?
3. Give one absolute path and one relative path from your lab.
4. What happened after you ran `cp`?
5. What happened after you ran `mv`?
6. Why should you verify a path before using `rm`?

## Success criteria

- All commands completed without unexpected errors.
- You can explain absolute vs relative paths.
- You verified the copied file and renamed file.
- You can explain why deletion commands require care.

Do not mark the lab complete until you have personally run and verified it.

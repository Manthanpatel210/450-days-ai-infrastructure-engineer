# Day 2 Command Reference — Linux Navigation and Files

Run these commands in Ubuntu/WSL.

## Show your location and identity

```bash
pwd
whoami
```

## List files

```bash
ls
ls -l
ls -la
```

## Navigate

```bash
cd ~
pwd
cd ..
pwd
cd ~
```

## Inspect common system directories

```bash
ls /
ls /etc
ls /var/log
```

These are inspection commands. Do not edit or delete system files during this exercise.

## Create the practice directory and files

```bash
mkdir -p ~/day2-linux-lab/documents
mkdir -p ~/day2-linux-lab/backup
cd ~/day2-linux-lab
touch documents/linux-basics.txt
echo "Linux paths and file operations - Day 2" > documents/linux-basics.txt
cat documents/linux-basics.txt
```

## Copy and verify

```bash
cp documents/linux-basics.txt backup/linux-basics.txt
ls -l documents
ls -l backup
cat backup/linux-basics.txt
```

## Rename and move a separate practice file

```bash
touch documents/rename-me.txt
mv documents/rename-me.txt documents/renamed-file.txt
ls -l documents
```

## View a file page by page

```bash
less documents/linux-basics.txt
```

Press `q` to exit `less`.

## Verify the complete lab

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

## Optional cleanup — only after verifying the lab

If you want to remove only this disposable practice directory after you have finished and checked it:

```bash
cd ~
pwd
ls -ld day2-linux-lab
```

Only if the displayed directory is exactly `/home/YOUR_USERNAME/day2-linux-lab`, you may remove that practice directory with:

```bash
rm -r ~/day2-linux-lab
```

Do not use `rm -rf` or wildcards for this lesson. You can also keep the lab for later review.

## Important distinction

- `cp` copies; the original remains.
- `mv` moves or renames.
- `rm` removes; terminal deletion is not normally reversible.

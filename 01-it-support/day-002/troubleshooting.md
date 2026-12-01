# Day 2 Troubleshooting — Linux Navigation and Files

## 1. `No such file or directory`

**Possible cause:** The path is misspelled, the directory has not been created, or you are using the wrong current directory.

**Check:**

```bash
pwd
ls
ls -la
```

Use `mkdir -p` to create the intended practice directory, then retry with the correct path.

## 2. `Permission denied`

**Possible cause:** Your account does not have permission to access or change the target.

**Check:**

```bash
ls -ld DIRECTORY_NAME
ls -l FILE_NAME
whoami
```

For today's lab, work under your own home directory. Do not use `sudo` to bypass a permissions problem without understanding it.

## 3. `cp: cannot stat ...`

**Possible cause:** The source file does not exist at the path supplied.

**Check:**

```bash
pwd
ls -l documents
```

Create the sample file first or correct the source path.

## 4. `mv: cannot stat ...`

**Possible cause:** The source file name or location is incorrect.

**Check:**

```bash
pwd
ls -la documents
```

Remember that Linux filenames are case-sensitive: `Notes.txt` and `notes.txt` are different names.

## 5. `less` appears not to close

Press the lowercase `q` key to quit the pager and return to the shell.

## 6. A command created a file in the wrong place

Run:

```bash
pwd
find ~/day2-linux-lab -maxdepth 3 -type f -print
```

Use `mv` with explicit source and destination paths to correct a misplaced practice file. Verify the result with `ls`.

## 7. Command not found

Check spelling and ensure you are in Ubuntu/WSL. Some minimal Linux environments may not include every utility by default. Share the exact error before installing packages.

## Safety reminder

Do not experiment with `rm -rf`, wildcards, or deletion in system directories. If you are uncertain what a command will affect, stop and ask before running it.

## Report an issue

When asking for help, send:
- The exact command you entered.
- The complete error message.
- Output of `pwd`.
- Output of `ls -la` for the relevant practice directory.

Never include passwords, access tokens, private keys or other secrets.

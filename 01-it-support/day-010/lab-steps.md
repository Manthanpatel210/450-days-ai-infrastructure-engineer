# Day 10 Lab — Linux Filesystem Operations

## Environment
Existing Ubuntu WSL on Windows 11. No extra VM or installation required.

## Part A — Navigation and hidden files (10 minutes)
1. Run `pwd`.
2. Create and enter `~/day10-filesystem-lab`.
3. Run `ls -lah`.
4. Explain what the -a, -l and -h options contribute.

## Part B — Build a simulated application directory (15 minutes)
1. Create app/config, app/logs and app/releases.
2. Create app.conf, app.log and version.txt.
3. Add a short harmless line to each file.
4. Inspect the directory tree using find.

## Part C — Find and inspect (15 minutes)
1. Find all .conf files under app.
2. Find all .log files under app.
3. Run file and stat against app/config/app.conf.
4. Explain why a filename extension alone does not prove file content type.

## Part D — Storage and safe file operations (10 minutes)
1. Run df -h.
2. Run du -sh app.
3. Copy app.conf to a backup file.
4. Rename version.txt to version-current.txt.
5. Verify the result with find.
6. Remove only the backup file you just created, after checking its path.

## Part E — Practical challenge (10 minutes)
A simulated application owner reports: "The configuration file seems to be missing, and the application log folder is taking up space."

Without changing system files:
- Find the configuration file.
- Identify the log directory.
- Compare filesystem free space with the app directory size.
- Inspect the configuration file metadata.
- Write a short diagnosis with the commands and evidence.

## Evidence
Record command outputs in your own words, paths found, disk usage results, and any issue encountered. Do not upload sensitive host details.

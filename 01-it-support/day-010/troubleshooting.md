# Day 10 Troubleshooting — Filesystem Operations

## Command reports no such file
- Run `pwd` to confirm current location.
- Run `ls -lah` to inspect the directory.
- Check spelling, case and relative versus absolute paths.
- Use find only within a known practice directory.

## Hidden file is not visible
- Use `ls -lah` or `ls -la`.
- Names beginning with a dot are hidden in ordinary listings.

## Disk is full
- Use `df -h` to identify the full filesystem.
- Use `du -sh DIRECTORY` to measure a candidate directory.
- Do not delete files until ownership, purpose and backup requirements are understood.

## Directory size differs from filesystem usage
- df reports filesystem-level capacity and usage.
- du estimates usage by walking a selected directory tree.
- Filesystem metadata, deleted-but-open files, permissions and mount boundaries can cause differences.

## File extension and file type disagree
- Use `file PATH` to inspect content signatures.
- Do not assume a file is a valid configuration or log merely because of its extension.

## Safe deletion
- Confirm `pwd` and inspect the exact target with `ls -l`.
- Delete only the known practice file.
- Avoid sudo, recursive deletion and broad wildcards in this exercise.

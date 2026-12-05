# Week 1 Project Troubleshooting

## PowerShell command not recognised
- Confirm you are using Windows PowerShell.
- Run Windows commands in PowerShell, not inside Ubuntu/WSL.
- Check spelling and quotation marks.

## Linux command not recognised
- Confirm the Ubuntu/WSL terminal is open.
- Check the command spelling.
- Use `command --help` or `man command` for supported options.

## WSL is not installed or does not start
- Run `wsl --status` and `wsl --list --verbose` in PowerShell.
- Record the exact error.
- Do not reinstall or change Windows features without checking first.

## Permission denied in Linux
- Check the file path and permissions with `ls -l filename`.
- Confirm you own the file or have the required access.
- Do not use `sudo` automatically; understand why elevated privileges are needed.

## Inventory report is empty or incomplete
- Run each command separately to identify which one failed.
- Confirm the output path exists.
- Check whether the command is running in the correct shell.

## Disk or memory capacity is low
- Do not create a VM.
- Check running applications and available storage.
- Do not delete unknown system files to free space.

## Privacy reminder
Do not upload raw system reports, serial numbers, device IDs, account names, product keys, private IP addresses, passwords or secrets to a public GitHub repository. Share only a sanitized summary.

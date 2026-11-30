# Day 001 Troubleshooting Log

Record only problems that actually occurred. Do not invent results. Remove passwords, tokens, personal details and unique identifiers before sharing logs or screenshots.

## Issue record template

### Issue
- **Symptom/error message:**
- **Where it happened (Windows PowerShell / Ubuntu / GitHub):**
- **Command or step used (remove sensitive values):**
- **What I checked:**
- **Likely cause:**
- **Resolution / next step:**
- **What I learned:**

## Common safe checks

| Symptom | First checks |
|---|---|
| Computer feels slow | Task Manager → Processes; inspect CPU, Memory and Disk usage. |
| Low memory warning | Task Manager → Performance → Memory; close unnecessary apps if appropriate. |
| Low disk space | Settings → System → Storage; identify large files before removing anything. |
| Wi-Fi disconnected | Check Wi-Fi is enabled and whether other devices can connect. |
| WSL command not found | Confirm Windows version and whether WSL is installed; record the exact message. |
| Ubuntu does not launch | Run `wsl --list --verbose` in PowerShell and record the output after removing identifying details. |
| `sudo apt update` fails | Check internet connection and the exact package/repository error. |
| `chmod: cannot access ... No such file or directory` | Run `pwd`, `ls -l`, then `cd ~/linux-notes`; confirm `introduction.txt` exists. |
| Permission output is not `-rw-------` | Run `chmod 600 ~/linux-notes/introduction.txt`, then verify with `ls -l`. |
| Password appears invisible in Ubuntu | This is normal for terminal password prompts; type carefully and press Enter. |

## chmod correction — important

Run inside Ubuntu/WSL:
```bash
cd ~/linux-notes
chmod 600 introduction.txt
ls -l introduction.txt
```

Or use the full path:
```bash
chmod 600 ~/linux-notes/introduction.txt
```

Expected permission string:
```text
-rw-------
```

Do not run `chmod` in Windows PowerShell. Do not uninstall drivers, change firmware settings, reset Windows, alter partitions or disable security controls as part of this introductory exercise.

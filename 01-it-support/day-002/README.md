# Day 002 — Linux Terminal and File-System Navigation

**Roadmap day:** 2 of 450  
**Scheduled date:** Tuesday, 1 December 2026  
**Phase:** 01 — IT Support  
**Study time:** 210 minutes (3 hours 30 minutes)

## Learning objectives

By the end of this session, I should be able to:
- Explain the Linux root directory `/` and common directories such as `/home`, `/etc`, `/var`, `/tmp` and `/usr`.
- Distinguish absolute paths from relative paths.
- Navigate directories with `pwd`, `ls` and `cd`.
- Create directories and files with `mkdir` and `touch`.
- Read text files with `cat` and `less`.
- Copy, move and rename files with `cp` and `mv`.
- Use `rm` cautiously and verify a target before deleting it.

## Daily schedule

| Activity | Time |
|---|---:|
| TuteDude Linux — continue the scheduled Module 02 content; record the actual lecture title and timestamp | 60 min |
| Free learning — Linux command line and file-system basics | 30 min |
| Ubuntu/WSL practical lab | 60 min |
| GitHub documentation and review | 30 min |
| Interview preparation | 30 min |
| **Total** | **210 min** |

## TuteDude syllabus accuracy

The supplied course schedule places Module 02 across Days 1–3. Its exact title and lecture breakdown have not been supplied. Continue with the next lesson shown in the course and record its real title and timestamp. Do not assume or invent a lecture name.

## Free-learning assignment

Search YouTube for: **Linux Command Line Tutorial for Beginners — freeCodeCamp.org**. Watch a 30-minute section focused on navigation, paths and basic file operations. Record the actual video title and the timestamps watched.

## Practical lab

Follow [lab-steps.md](lab-steps.md). Run commands inside Ubuntu/WSL, not Windows PowerShell. Use [commands.md](commands.md) as a reference.

The lab creates a practice directory under your home directory:
`~/day2-linux-lab`

Expected final structure:
```text
day2-linux-lab/
├── documents/
│   └── linux-basics.txt
└── backup/
    └── linux-basics.txt
```

## Interview preparation — 10 questions

Try answering these aloud before checking the notes.

1. What is the Linux root directory?
2. What is the difference between `/` and `~`?
3. What is an absolute path?
4. What is a relative path?
5. What does `pwd` display?
6. What is the difference between `ls` and `ls -la`?
7. What does `mkdir -p` do?
8. What is the difference between `cp` and `mv`?
9. Why should you be careful with `rm`?
10. Where would you normally look for system configuration files and system logs?

### Short model answers

1. `/` is the top-level directory of the Linux filesystem.
2. `/` is the filesystem root; `~` is the current user's home directory.
3. An absolute path starts at `/`, for example `/home/user/documents`.
4. A relative path is interpreted from the current working directory.
5. `pwd` prints the current working directory.
6. `ls` lists visible entries; `ls -la` includes hidden entries and detailed metadata.
7. `mkdir -p` creates parent directories as needed and does not fail if the target directory already exists.
8. `cp` copies; `mv` moves or renames.
9. `rm` can permanently remove files; verify the exact path before running it.
10. Configuration is commonly under `/etc`; many logs are under `/var/log`.

## Security

- Run practice commands only inside your own lab directory.
- Check your current location with `pwd` before file operations.
- Never practise deletion with wildcards or commands such as `rm -rf /`.
- Do not use `sudo` unless a task genuinely requires administrator privileges.
- Never upload passwords, tokens, private keys, personal data or `.env` files.

## Completion checklist

- [ ] Completed 60 minutes of the scheduled TuteDude Module 02 content.
- [ ] Recorded the actual lecture title and timestamp.
- [ ] Watched 30 minutes of the assigned free-learning topic.
- [ ] Explained absolute and relative paths.
- [ ] Identified common Linux directories.
- [ ] Completed all steps in [lab-steps.md](lab-steps.md).
- [ ] Verified the final lab directory structure.
- [ ] Answered all 10 interview questions.
- [ ] Saved only genuine, privacy-checked screenshots in [screenshots/](screenshots/).

## Reflection — complete after the lab

- What is the difference between an absolute and relative path?
- Which Linux directory was unfamiliar to me?
- How did I verify that my copy and move commands worked?
- What safety check did I perform before using `rm`?
- What error did I encounter, if any, and how did I fix it?

**Status:** Prepared for study. Mark Day 2 complete only after the learning and lab have actually been completed.

# Day 001 — Computer Hardware, Windows and Linux Introduction

**Roadmap day:** 1 of 450  
**Date:** Monday, 30 November 2026  
**Phase:** 01 — IT Support  
**Study time:** 210 minutes (3 hours 30 minutes)

## Learning objectives
By the end of this session, I should be able to:
- Identify CPU, RAM, SSD/HDD, motherboard, GPU, cooling and network adapter.
- Explain hardware, software and operating-system fundamentals.
- Inspect Windows hardware and OS information safely.
- Explain why Linux is widely used in servers and cloud infrastructure.
- Open Ubuntu using WSL2 (or an existing Ubuntu installation).
- Use basic Linux navigation and file commands.
- Explain Linux owner/group/other permissions.
- Set a file to owner-only read/write permissions with `chmod 600`.

## Daily schedule
| Activity | Time |
|---|---:|
| TuteDude Linux — use the supplied Day 1 module schedule; record the actual lecture title and timestamp | 60 min |
| One assigned free video on computer hardware and operating systems | 30 min |
| Windows inspection and Linux terminal lab | 60 min |
| GitHub documentation and review | 30 min |
| Interview preparation | 30 min |
| **Total** | **210 min** |

## TuteDude syllabus accuracy
The supplied Linux schedule identifies Module 01 as “Introduction” on Day 1 and Module 02 across Days 1–3. The exact Module 02 title and lecture breakdown have not yet been supplied. Do not invent lecture names or timestamps. Record the actual title shown in the course.

## Practical lab
Follow [lab-steps.md](lab-steps.md) and run the safe commands in [commands.md](commands.md).

The Linux permission exercise must be run inside Ubuntu/WSL:
```bash
cd ~/linux-notes
chmod 600 introduction.txt
ls -l introduction.txt
```
Expected permission string:
```text
-rw-------
```

## Evidence
Add genuine screenshots to [screenshots/](screenshots/) after checking that they contain no passwords, keys, serial numbers, personal data or other sensitive information. Do not fabricate screenshots or lab results.

## Security
- Use least privilege.
- Keep account passwords private.
- Do not upload credentials, private keys, recovery codes or `.env` files.
- Do not publish serial numbers or unique device identifiers.
- Use `chmod 600` for the sample file and understand its owner-only permissions.

## Completion checklist
- [ ] Completed 60 minutes of the assigned TuteDude Linux content.
- [ ] Recorded the actual course lecture title and timestamp.
- [ ] Watched 30 minutes of the assigned free lesson.
- [ ] Inspected CPU, memory, disk and GPU in Task Manager where available.
- [ ] Ran the Windows inspection commands.
- [ ] Opened or installed Ubuntu/WSL2.
- [ ] Practised the Linux commands.
- [ ] Created `linux-notes/introduction.txt`.
- [ ] Applied and verified `chmod 600`.
- [ ] Answered the 10 interview questions.
- [ ] Added only genuine, privacy-checked screenshots.

## Reflection
Complete after the lab:
- What did I discover about my computer?
- Which Linux command was new to me?
- What does `-rw-------` mean?
- What problem did I encounter, and how did I solve it?

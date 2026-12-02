# Day 003 — Linux Commands, System Information and Help

**Roadmap day:** 3 of 450  
**Scheduled date:** Wednesday, 2 December 2026  
**Phase:** 01 — IT Support  
**Study time:** 210 minutes (3 hours 30 minutes)

## Learning objectives

By the end of this session, I should be able to:
- Find command documentation using `man` and `--help`.
- Identify the Linux distribution and kernel version.
- Inspect memory, filesystem capacity and block devices.
- View running processes safely.
- Search command output with `grep`.
- Count lines and words with `wc`.
- Save command output to a text file using output redirection.

## Daily schedule

| Activity | Time |
|---|---:|
| TuteDude Linux — complete the remaining scheduled Module 02 content shown in the course | 60 min |
| Free learning — selected section of the assigned Linux command course | 30 min |
| Ubuntu/WSL practical lab | 60 min |
| GitHub documentation and review | 30 min |
| Interview preparation | 30 min |
| **Total** | **210 min** |

## TuteDude syllabus accuracy

The supplied Linux course schedule places Module 02 across Days 1–3. The exact module title and lecture breakdown have not been supplied. Complete the remaining lessons displayed in your course and record the real lecture title and timestamp. Do not invent a lesson name.

## Free-learning assignment

Watch **The 50 Most Popular Linux & Terminal Commands — Full Course for Beginners**, by freeCodeCamp.org:

https://www.youtube.com/watch?v=ZtqBQ68cfJc

For today's 30-minute session, watch approximately **2:32:10–3:02:10**. This section covers `find`, `grep`, `du`, `df`, `history`, `ps`, `top` and process-related commands. Pause and practise the safe inspection commands; do not run unfamiliar destructive commands.

## Practical lab

Follow [lab-steps.md](lab-steps.md) and use [commands.md](commands.md).

The lab creates a report directory under `~/day3-linux-lab`, collects basic system information and saves command output to a report file.

## Interview preparation — 10 questions

1. What is the Linux kernel?
2. How can you identify the Linux distribution?
3. What is the difference between `uname -r` and `cat /etc/os-release`?
4. What does `free -h` show?
5. What does `df -h` show?
6. What is a process?
7. What is the difference between `ps` and `top`?
8. What does `grep` do?
9. What is the difference between `>` and `>>`?
10. Why should an administrator inspect a command's help before using unfamiliar options?

### Short model answers

1. The kernel is the core of the operating system; it manages hardware resources and provides services to programs.
2. Read `/etc/os-release`.
3. `uname -r` prints the running kernel release; `/etc/os-release` identifies the distribution and version.
4. `free -h` displays memory and swap usage in human-readable units.
5. `df -h` displays filesystem space usage and available capacity.
6. A process is a running instance of a program.
7. `ps` displays a process snapshot; `top` provides a continuously updating process view.
8. `grep` searches input for lines matching a pattern.
9. `>` creates or overwrites a file; `>>` appends to a file.
10. Help reduces mistakes by explaining syntax, options and expected behaviour.

## Security and operational safety

- Use read-only inspection commands for this lab.
- Do not terminate processes or change system configuration.
- Do not run unfamiliar commands with `sudo`.
- Do not publish full system reports if they reveal usernames, hostnames, network details or other private information.
- Never upload passwords, API keys, tokens, private keys or `.env` files.

## Completion checklist

- [ ] Completed 60 minutes of the remaining TuteDude Module 02 lessons.
- [ ] Recorded the actual lecture title and timestamp.
- [ ] Watched the assigned 30-minute freeCodeCamp section.
- [ ] Used `man` or `--help` to inspect command documentation.
- [ ] Identified the distribution and kernel.
- [ ] Inspected memory, disk and running processes.
- [ ] Used `grep` and output redirection.
- [ ] Completed the practical lab and verified the report file.
- [ ] Answered all 10 interview questions.
- [ ] Added only genuine, privacy-checked evidence to `screenshots/`.

## Reflection — complete after the lab

- Which command helped you identify your Linux distribution?
- What is the difference between RAM usage and disk usage?
- What did you learn from the process list?
- What did `grep` find in your report?
- What did you check before sharing your terminal screenshot?

**Status:** Prepared for study. Day 3 is not marked complete until the learning and lab have actually been completed.

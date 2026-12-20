# Day 11 Notes — Linux Processes and Monitoring

## 1. Program vs process
- A **program** is stored instructions, usually in a file.
- A **process** is a running instance of a program.
- Each process has a Process ID (**PID**).
- A process can have a Parent Process ID (**PPID**).
- A process may start child processes.

## 2. Essential process concepts
- **Foreground process:** attached to the current terminal.
- **Background process:** runs without occupying the current terminal prompt.
- **Process state:** a short status indicator; common states include running/runnable, sleeping, stopped and zombie.
- **Signal:** a message sent to a process. SIGTERM asks it to terminate gracefully; SIGKILL forces termination and should not be the first choice.

## 3. High-value commands
| Command | What it tells you |
|---|---|
| `ps` | Processes associated with the current terminal |
| `ps aux` | Broad process snapshot |
| `top` | Live process and resource view; press `q` to quit |
| `pgrep -a NAME` | Matching process IDs and command lines |
| `free -h` | Memory and swap summary |
| `uptime` | Uptime and load averages |
| `df -h` | Filesystem capacity and available space |
| `nproc` | Number of available processing units |

## 4. Resource thinking
- CPU usage describes processor time being used.
- Memory (RAM) holds active working data.
- Disk capacity describes filesystem space; it is not the same as RAM.
- Load average is a measure of runnable and uninterruptible work over time. Interpret it in relation to available CPU capacity; do not treat one number alone as proof of a problem.

## 5. Troubleshooting method
1. Observe the symptom.
2. Check relevant resources.
3. Identify the process and its PID.
4. Gather evidence before changing anything.
5. Make only a safe, justified change.
6. Re-check to confirm the result.

## 6. Real-world example
A Linux application seems slow. First inspect load and CPU with `uptime` and `top`, memory with `free -h`, and disk capacity with `df -h`. Then inspect the relevant application process. Do not kill a process simply because its name is unfamiliar or its CPU usage is temporarily high.

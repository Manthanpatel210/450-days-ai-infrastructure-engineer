# Day 11 Lab — Inspect Linux Processes and System Resources

**Environment:** Ubuntu in WSL. No additional VM or software installation is required.

## Part A — Baseline inspection (10 minutes)
1. Open Ubuntu.
2. Run `whoami`, `hostname`, `uptime` and `nproc`.
3. Run `free -h` and `df -h`.
4. Write one sentence explaining what each command measures.

## Part B — Process snapshot and live view (15 minutes)
1. Run `ps` and then `ps aux`.
2. Run `ps -eo pid,ppid,stat,comm,%cpu,%mem --sort=-%cpu | head`.
3. Identify the column for PID, PPID, process state, CPU and memory.
4. Run `top`; observe the summary and process list; press `q` to exit.
5. Explain why a snapshot and a live view are both useful.

## Part C — Safe process lifecycle (15 minutes)
1. Start a temporary process: `sleep 300 &`.
2. Save its PID in the current shell: `LAB_PID=$!`.
3. Print it: `echo "$LAB_PID"`.
4. Inspect it: `ps -p "$LAB_PID" -o pid,ppid,stat,comm`.
5. Stop only this lab process: `kill -TERM "$LAB_PID"`.
6. Check again with `ps -p "$LAB_PID" -o pid,stat,comm`.

## Part D — Practical challenge (20 minutes)
**Scenario:** A user reports that a Linux server feels slow. You have no permission to make changes yet.

Create `~/day11-process-lab/health-check.txt` containing:
- Current uptime and load average.
- Available CPU count.
- Memory summary.
- Filesystem capacity summary.
- A short process snapshot showing the highest CPU consumers.
- Three observations written in your own words.

Answer:
1. Which resource would you investigate first based on your evidence?
2. What additional information would you request before changing anything?
3. Why is terminating an unfamiliar process unsafe?

Do not manufacture high CPU or memory usage. A healthy system is a valid result.

## Expected evidence
- You can identify the PID of your temporary `sleep` process.
- You can explain the purpose of `ps`, `top`, `free -h`, `uptime` and `df -h`.
- Your report contains observations, not unsupported claims.

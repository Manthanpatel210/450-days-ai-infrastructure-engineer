# Day 12 Lab — Investigate a Simulated Application Log

**Environment:** Ubuntu in WSL. No additional software installation is needed.

## Part A — Create the sample log (10 minutes)
1. Create `~/day12-log-lab`.
2. Create `sample.log` using the commands in `commands.md`.
3. Display it with `cat`.
4. Read it using `less`; press `q` to exit.

## Part B — Inspect entries (10 minutes)
1. Use `head -n 5 sample.log`.
2. Use `tail -n 5 sample.log`.
3. Explain what each command displays.

## Part C — Search and count (15 minutes)
1. Find all ERROR lines with `grep -n "ERROR" sample.log`.
2. Search case-insensitively with `grep -in "error" sample.log`.
3. Count errors with `grep -ic "error" sample.log`.
4. Count warnings with `grep -ic "warn" sample.log`.
5. Count all lines with `wc -l sample.log`.
6. Use `grep -i "error" sample.log | sort | uniq -c` and explain the output.

## Part D — Live log and report (10 minutes)
1. In one terminal, run `tail -f sample.log`.
2. In another terminal, append a new INFO line using the optional command in `commands.md`.
3. Observe the new line appear.
4. Stop the follower with Ctrl+C.
5. Create `analysis.txt` using the report commands.

## Part E — Independent challenge (15 minutes)
**Scenario:** The application support team reports database timeouts and authentication failures.

Write a short incident note answering:
1. How many ERROR entries are in the sample?
2. Which error message repeats?
3. What warning is present?
4. What additional evidence would you request before identifying root cause?
5. What would you send to the application team?

Use only evidence in the sample log. Do not claim the database itself is definitely down; the log shows an application-reported connection timeout, not its root cause.

## Expected evidence
- You can display, search and count log entries.
- You can explain a pipe.
- You can follow an appended log line and stop safely.
- Your incident note separates observed facts from assumptions.

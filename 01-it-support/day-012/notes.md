# Day 12 Notes — Linux Text Processing and Log Analysis

## 1. Why logs matter
Logs are records of events produced by an operating system or application. Engineers use them to understand what happened, when it happened and whether an error repeats.

## 2. Essential commands
| Command | Purpose |
|---|---|
| `cat file` | Print a small file |
| `less file` | Read a large file interactively; press `q` to quit |
| `head file` | Show the first 10 lines by default |
| `tail file` | Show the last 10 lines by default |
| `tail -f file` | Continue displaying appended lines |
| `grep "ERROR" file` | Search for matching lines |
| `grep -i` | Ignore case |
| `grep -n` | Include line numbers |
| `wc -l file` | Count lines |
| `sort file` | Sort lines |
| `uniq -c` | Count adjacent repeated lines (normally sort first) |

## 3. Pipes
A pipe (`|`) sends the standard output of one command to the standard input of another.

Example:
```bash
grep -i "error" app.log | wc -l
```
This counts the lines containing the word error (case-insensitive).

## 4. Redirection
- `>` writes output to a file, replacing its previous contents.
- `>>` appends output to the end of a file.
- `2>` redirects standard error.
Be careful: `>` can overwrite important data.

## 5. Real-world troubleshooting workflow
1. Confirm which application and time period are affected.
2. Identify the correct log file and check its permissions.
3. Inspect recent entries with `tail`.
4. Search relevant terms with `grep`.
5. Count or group repeated messages.
6. Correlate timestamps with the reported incident.
7. Record findings and escalate with evidence; don't change or delete logs.

## 6. Important limitations
A matching word does not automatically prove root cause. A log may be incomplete, rotated, delayed or written in a different timezone. Check context and timestamps before drawing conclusions.

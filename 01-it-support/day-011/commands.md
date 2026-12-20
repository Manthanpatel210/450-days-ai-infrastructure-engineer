# Day 11 Commands — Process and Resource Inspection

Run these in Ubuntu/WSL.

## System overview
```bash
whoami
hostname
uptime
nproc
free -h
df -h
```

## Process inspection
```bash
ps
ps aux
ps -eo pid,ppid,stat,comm,%cpu,%mem --sort=-%cpu | head
top
```
Press `q` to exit `top`.

## Search for a process
```bash
pgrep -a sleep
```

## Create and inspect a safe practice process
```bash
sleep 300 &
LAB_PID=$!
echo "Lab process PID: $LAB_PID"
ps -p "$LAB_PID" -o pid,ppid,stat,comm
```

## Stop only the process created by this lab
```bash
kill -TERM "$LAB_PID"
ps -p "$LAB_PID" -o pid,stat,comm
```
If the process has exited, `ps` may show only the header or no matching process. Do not copy a PID from another machine or terminate an unfamiliar process.

## Optional evidence
```bash
mkdir -p ~/day11-process-lab
{
  echo "=== Uptime ==="
  uptime
  echo "=== CPU count ==="
  nproc
  echo "=== Memory ==="
  free -h
  echo "=== Filesystems ==="
  df -h
  echo "=== Top CPU processes (snapshot) ==="
  ps -eo pid,ppid,stat,comm,%cpu,%mem --sort=-%cpu | head
} | tee ~/day11-process-lab/system-observation.txt
```
Review the report before sharing it. Remove usernames, hostnames or other details you do not want public.

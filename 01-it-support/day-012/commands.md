# Day 12 Commands — Text Files and Log Analysis

Run these in Ubuntu/WSL.

## Read files
```bash
cat sample.log
less sample.log
head sample.log
tail sample.log
head -n 5 sample.log
tail -n 5 sample.log
```
Press `q` to exit `less`.

## Search
```bash
grep "ERROR" sample.log
grep -i "error" sample.log
grep -n "ERROR" sample.log
grep -in "timeout" sample.log
```

## Count and filter
```bash
wc -l sample.log
grep -i "error" sample.log | wc -l
grep -i "error" sample.log | sort
grep -i "error" sample.log | sort | uniq -c
```

## Follow a changing log
```bash
tail -f sample.log
```
Press Ctrl+C to stop following.

## Create a practice log
```bash
mkdir -p ~/day12-log-lab
cd ~/day12-log-lab

cat > sample.log <<'EOF'
2026-12-21 09:00:00 INFO application started
2026-12-21 09:01:12 INFO user session created
2026-12-21 09:02:30 ERROR database connection timeout
2026-12-21 09:03:10 WARN retrying database connection
2026-12-21 09:03:40 ERROR database connection timeout
2026-12-21 09:04:05 INFO cache initialised
2026-12-21 09:05:22 ERROR authentication failed
2026-12-21 09:06:00 INFO health check passed
2026-12-21 09:07:15 WARN response time elevated
2026-12-21 09:08:30 ERROR database connection timeout
EOF
```

## Save a small report
```bash
{
  echo "=== RECENT ENTRIES ==="
  tail -n 5 sample.log
  echo "=== ERROR LINES ==="
  grep -in "error" sample.log
  echo "=== ERROR COUNT ==="
  grep -ic "error" sample.log
  echo "=== WARNING COUNT ==="
  grep -ic "warn" sample.log
} | tee analysis.txt
```

## Follow a live file (optional)
In terminal 1, run `tail -f sample.log`. In terminal 2, append a test line:
```bash
echo "2026-12-21 09:10:00 INFO test event appended" >> ~/day12-log-lab/sample.log
```
Stop the follower with Ctrl+C.

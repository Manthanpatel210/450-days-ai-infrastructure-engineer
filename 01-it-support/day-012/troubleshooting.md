# Day 12 Troubleshooting

## `less` does not exit
Press `q` while the terminal has focus.

## `grep` returns no output
The pattern may not exist or the case may differ. Try `grep -i` for a case-insensitive search and check the file path.

## `uniq -c` does not combine repeated lines
`uniq` detects adjacent duplicates only. Sort first when appropriate:
`sort sample.log | uniq -c`.
For grouping matching error lines, use:
`grep -i error sample.log | sort | uniq -c`.

## `tail -f` appears stuck
It is waiting for new lines. Append a test line from another terminal, or press Ctrl+C to stop following.

## Output was overwritten
A single `>` replaces file contents. Use `>>` when you intend to append. Recreate the practice file from the commands if necessary.

## Log contains sensitive information
Do not paste or upload real production logs publicly. Logs can contain credentials, personal data, session IDs and internal IP addresses. Use sanitized examples.

## Safety reminder
Only work in `~/day12-log-lab`. Do not edit, truncate or delete system logs.

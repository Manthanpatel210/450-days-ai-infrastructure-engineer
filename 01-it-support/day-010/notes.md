# Day 10 Notes — High-Value Linux File Operations

## 1. Navigation and listing
- `pwd`: print current directory.
- `cd PATH`: change directory.
- `ls -lah`: list normal and hidden entries with human-readable sizes and details.
- A name beginning with a dot is hidden from a normal `ls` listing.

## 2. Find files
- `find PATH -type f -name 'NAME'`: find regular files by exact name pattern.
- `find PATH -type d -name 'NAME'`: find directories by name.
- Keep the search scope narrow to avoid slow or noisy searches.

## 3. File metadata
- `file PATH`: identify likely file type from content.
- `stat PATH`: show metadata such as size, permissions and timestamps.
- File extensions are names; they do not guarantee the actual file format.

## 4. Storage visibility
- `df -h`: show filesystem capacity and free space.
- `du -sh PATH`: show total space used by a file or directory.
- `df` answers how full a filesystem is; `du` helps identify which directory is using space.

## 5. File operations
- `mkdir -p PATH`: create directories, including missing parents.
- `touch FILE`: create an empty file or update timestamps.
- `cp SOURCE DESTINATION`: copy.
- `mv SOURCE DESTINATION`: move or rename.
- `rm FILE`: remove a file; deletion is not normally reversible.
- `rm -r DIRECTORY`: recursively remove a directory; use only after carefully verifying the path.

## 6. Real-world troubleshooting order
1. Confirm current location with pwd.
2. Inspect the target with ls -lah.
3. Check filesystem capacity with df -h.
4. Measure the relevant directory with du -sh.
5. Find the expected file with find.
6. Inspect metadata and file type with stat and file.
7. Make only the smallest safe change.

## Security
Avoid destructive commands until the exact path is confirmed. Never run broad recursive deletion commands on unknown paths or system directories.

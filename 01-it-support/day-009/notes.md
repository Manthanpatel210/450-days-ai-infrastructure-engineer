# Day 9 Notes — Linux Permissions and Ownership

## 1. Permission categories
- User (u): owner of the file.
- Group (g): members of the file's group.
- Others (o): everyone else.

## 2. Permission symbols
- r = read = 4
- w = write = 2
- x = execute = 1

Examples:
- 7 = rwx
- 6 = rw-
- 5 = r-x
- 4 = r--

## 3. Common numeric modes
- 755 = owner rwx, group r-x, others r-x.
- 644 = owner rw-, group r--, others r--.
- 700 = owner rwx, group ---, others ---.
- 750 = owner rwx, group r-x, others ---.
- 640 = owner rw-, group r--, others ---.
- 600 = owner rw-, group ---, others ---.

## 4. Commands
- `chmod`: changes file or directory permissions.
- `chown`: changes file owner (and optionally group).
- `chgrp`: changes file group.
- `umask`: controls permissions removed from newly created items.
- `stat`: displays detailed metadata.
- `ls -l`: displays permissions, owner and group.

## 5. Symbolic chmod examples
- `chmod u+x FILE`: add execute for owner.
- `chmod g-w FILE`: remove write for group.
- `chmod o-r FILE`: remove read for others.

## 6. Umask
A common umask is 0022. Typical resulting defaults are 644 for regular files and 755 for directories. Actual defaults depend on the system and creation mode. Umask affects newly created items, not existing permissions.

## Security
Use least privilege. Avoid chmod 777 and unnecessary sudo. Do not change ownership or permissions of system files during beginner practice.

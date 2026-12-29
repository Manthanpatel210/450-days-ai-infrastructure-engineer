# Day 13 Notes — Linux Package Management

## 1. What is a package?
A package is a structured collection of software files and metadata that a package manager can install, update or remove.

Examples:
- `curl`: transfers data using URLs.
- `htop`: interactive process viewer.
- `tree`: displays directory structures.
- `nginx`: web server.

## 2. Repositories
A repository is a software source containing packages and metadata. APT uses configured repository sources to find package versions and dependencies.

Only use trusted, configured Ubuntu repositories in this lab.

## 3. APT vs dpkg
- APT is the higher-level package manager. It searches repositories and resolves dependencies.
- dpkg works with Debian packages and installed package records. It does not independently resolve repository dependencies in the same way APT does.

## 4. Essential commands

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh local package indexes |
| `apt search htop` | Search available package names/descriptions |
| `apt show htop` | Display package metadata |
| `apt-cache policy htop` | Show installed/candidate versions and sources |
| `sudo apt install htop` | Install a package and required dependencies |
| `dpkg -l` | List package records |
| `dpkg -s htop` | Inspect installed package status |
| `dpkg -L htop` | List files installed by the package |
| `command -v htop` | Find the executable in PATH |
| `htop --version` | Verify the program responds |

## 5. Important distinction
`apt update` refreshes package indexes. It does not upgrade installed software.

Installing a package can also install dependencies. Read the proposed package list and disk-space summary before confirming.

## 6. Safe operating workflow
1. Identify the software requirement.
2. Search for the package in configured repositories.
3. Inspect its description, candidate version and source.
4. Refresh indexes if needed.
5. Review the install plan.
6. Install only the required package.
7. Verify package status and executable.
8. Record the result.

## 7. Security and production awareness
- Prefer signed packages from trusted repositories.
- Avoid piping unknown internet scripts into a root shell.
- Apply updates through an approved maintenance process on production systems.
- Check dependencies, service impact, backups and rollback options before production changes.
- Keep package inventories and change records.

## 8. Evidence
Record the Ubuntu version, APT version, package name, candidate/installed version, command results and verification. Redact usernames, hostnames or other personal identifiers before publishing screenshots.

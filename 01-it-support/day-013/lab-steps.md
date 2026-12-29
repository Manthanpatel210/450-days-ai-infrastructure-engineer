# Day 13 Practical Lab — Package Management

## Objective
Use Ubuntu's package-management tools to inspect, install or verify a diagnostic utility, and prove that it works.

## Prerequisites
- Windows 11 and WSL2 Ubuntu 24.04.5 LTS.
- Access to the Ubuntu terminal.
- Internet access for refreshing package indexes and downloading a package.
- Basic understanding of Linux commands and `sudo`.

## Level 1 — Foundation: guided lab

### Step 1: Identify the system
Run:
```bash
cat /etc/os-release
apt --version
dpkg --version
```
Expected result: Ubuntu release information and APT/dpkg version information.

### Step 2: Inspect the package
Run:
```bash
apt search htop
apt show htop
apt-cache policy htop
```
Expected result: package search result, description and version/source information. A candidate version may be absent until indexes are refreshed.

### Step 3: Refresh package indexes
Run:
```bash
sudo apt update
```
Expected result: repository metadata downloads or reports that package indexes are current. Read the final summary. If an error appears, record it rather than hiding it.

### Step 4: Check whether htop is already installed
Run:
```bash
command -v htop
dpkg -s htop
```
If `command -v htop` returns a path and dpkg reports installed status, do not reinstall it.

If it is not installed, inspect the proposed action and install:
```bash
sudo apt install htop
```
Read the package list and confirm only if the action is expected.

### Step 5: Verify the installation
Run:
```bash
dpkg -s htop
dpkg -L htop
command -v htop
htop --version
```
Expected result: installed status, package file list, executable path and version output.

### Step 6: Launch and exit
Run:
```bash
htop
```
Expected result: interactive process display. Press `q` to exit.

## Level 2 — Engineering: independent challenge

Do not ask for the solution before attempting this.

1. Investigate whether `jq` is available in the configured Ubuntu repositories.
2. Record its package description.
3. Identify the candidate version and package source.
4. Use APT simulation to inspect what would be installed:
   `sudo apt install --simulate jq`
5. Do not install jq unless separately instructed.
6. Explain what the simulation tells you and what it does not prove.

Submit the commands you used, relevant output and a short explanation.

## Verification checklist
- [ ] Identified Ubuntu and package-manager versions.
- [ ] Searched for htop.
- [ ] Inspected package details and candidate version.
- [ ] Refreshed package indexes.
- [ ] Confirmed whether htop was already installed.
- [ ] Installed only if required.
- [ ] Verified package status and executable.
- [ ] Opened htop and exited safely.
- [ ] Completed the jq independent challenge.

## Common mistakes
- Confusing `apt update` with upgrading installed packages.
- Running package commands in PowerShell instead of Ubuntu.
- Assuming a package is installed because it appears in search results.
- Ignoring dependency or disk-space information before confirming.
- Using `sudo` without understanding the command.

## Completion criteria
The learner must explain APT vs dpkg, inspect a package, verify htop, complete the independent jq challenge and interpret the evidence. A lesson watched or command copied is not sufficient.

## Evidence to document
Record sanitized command output, package name/version, installed status, verification result, challenge findings and any errors encountered. Do not publish credentials or personal device identifiers.

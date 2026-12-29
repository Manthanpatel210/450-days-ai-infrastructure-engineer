# Day 13 Interview Preparation — Linux Package Management

Answer each question aloud before checking the model answer.

## 1. What is a Linux package?
A package is a structured collection of software files and metadata used for installation, updating and removal.

## 2. What is APT?
APT is a higher-level package-management tool used on Debian/Ubuntu systems. It searches repositories, installs packages and resolves dependencies.

## 3. What is dpkg?
dpkg is the lower-level Debian package tool. It manages local Debian packages and records installed package information.

## 4. What is the difference between apt update and apt upgrade?
`apt update` refreshes package indexes. `apt upgrade` upgrades installed packages using the updated indexes.

## 5. How do you search for a package?
Use `apt search package-name`.

## 6. How do you inspect package information?
Use `apt show package-name` and `apt-cache policy package-name`.

## 7. How do you check whether a package is installed?
Use `dpkg -s package-name` or inspect installed packages with `dpkg -l`.

## 8. Why should you inspect dependencies before installation?
A package may require additional software. Reviewing the proposed changes helps avoid unexpected changes and resource use.

## 9. Why should production package changes be controlled?
They can affect service availability, security, compatibility and rollback. Production changes need approval, testing, maintenance planning and recovery options.

## 10. What would you do if APT reports that it cannot locate a package?
Check the package name, refresh indexes with `sudo apt update`, search configured repositories and inspect the package candidate. Investigate network or repository errors if the problem continues.

## Practical interview task
Explain how you would safely install and verify a diagnostic tool on an Ubuntu server. Include package source, dependencies, verification and change-control considerations.

**Reminder:** These answers demonstrate foundational knowledge. Do not claim production administration experience based on this learning lab.

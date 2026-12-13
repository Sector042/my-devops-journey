# Day 10 — Package Management and Users

## Commands I learned
- `sudo` — run as root (borrow the manager's keys)
- `apt update` — refresh package catalog
- `apt install <package>` — install software
- `apt remove <package>` — uninstall software
- `apt search <term>` — find packages
- `adduser <name>` — create a user
- `su - <name>` — switch to another user
- `sudo -i` — become root
- `deluser --remove-home <name>` — delete user + home folder

## What I learned the hard way
- Always `apt update` before `apt install`.
- `sudo` is powerful — a typo can destroy the system. Respect it.
- `sudo -i` (root shell) is a trap for beginners. Prefer `sudo <command>`.
- New users get their own home folder and can't see yours.

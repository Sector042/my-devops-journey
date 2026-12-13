# Day 8 — Bandit Levels 11–15

## What each level taught me
| Level | Lesson |
|---|---|
| 10 → 11 | `base64 -d data.txt` |
| 11 → 12 | `cat data.txt \| tr 'A-Za-z' 'N-ZA-Mn-za-m'` (ROT13) |
| 12 → 13 | `xxd -r` + `file` + `gzip -d` / `bzip2 -d` / `tar -xf` (repeat) |
| 13 → 14 | `ssh -i sshkey.private bandit14@localhost -p 2220` |
| 14 → 15 | `echo "password" \| nc localhost 30000` |

## Passwords
- bandit11: ___
- bandit12: ___
- bandit13: ___
- bandit14: ___
- bandit15: ___

## What I learned the hard way
- Level 12 is a multi-step puzzle: hex → binary → decompress → repeat.
- The pattern is: `file` tells you what it is, then you decompress accordingly.
- SSH keys are the standard way to access servers in DevOps.
- `nc host port` = "connect to this port and talk to whatever is there."

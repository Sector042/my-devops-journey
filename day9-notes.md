# Day 9 — Processes and System Basics

## What I learned

- Everything running on Linux is a process.
- Every process has a PID (Process ID) — a unique number.
- `ps aux` shows a snapshot of all processes.
- `top` and `htop` show a live view.
- `kill <PID>` asks a process to stop politely.
- `kill -9 <PID>` forces it to stop immediately (last resort).
- `df -h` shows disk space. 100% full = things break.
- `free -h` shows memory. Look at `available`, not `free`.

## The troubleshooting checklist

When a server feels wrong, ask in this order:
1. Is the disk full? → `df -h`
2. Is memory exhausted? → `free -h`
3. Is something eating CPU? → `htop` (sort by CPU)
4. What's running? → `ps aux`
5. Kill the offender → `kill <PID>`, then `kill -9 <PID>` if needed

## Things I learned the hard way

- `ps aux` is overwhelming. Filter it: `ps aux | grep name`
- `kill` without `-9` is polite — the process can clean up.
- `kill -9` is the nuclear option — no cleanup, no saving. Use only when necessary.
- `free` looking low is normal — `buff/cache` is reusable. `available` is the real number.

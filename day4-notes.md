# Day 4 — Permissions

## The mental model
Every file has permissions for three groups:
- User (owner) — `u`
- Group — `g`
- Others — `o`

Each group can have:
- Read (`r`) = 4
- Write (`w`) = 2
- Execute (`x`) = 1

`rwxr-xr-x` = user can do everything, group and others can read + execute.

## Numeric values
- `644` = `-rw-r--r--` → normal files
- `755` = `-rwxr-xr-x` → scripts, folders
- `600` = `-rw-------` → private files

## Commands I learned
- `chmod +x file` — make executable
- `chmod -x file` — remove execute
- `chmod 644 file` — set numeric permissions
- `chmod 755 file` — set numeric permissions

## What I learned the hard way
- "Permission denied" usually means the file isn't executable → `chmod +x`
- Never `chmod 777`. Ever. It's a security hole.
- `ls -l` first 10 characters tell you everything.

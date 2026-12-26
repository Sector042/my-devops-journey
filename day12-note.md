## Day 12 — Scripting practice + piping

**What I did:**
- Rewrote scripts from memory (hello2.sh, age.sh, grade.sh)
- Learned to pipe one command's output into another
- Learned to extract a column with awk
- Learned to strip a character with tr
- Wrote disk_check.sh — checks if / is over 80% full

**What clicked:**
- A pipe `|` sends output of left command into right command
- awk 'NR==2 {print $5}' = "on line 2, print column 5"
- tr -d '%' = delete the % character

**What was hard:**
- Task 4 (disk_check.sh) — combining pipe + awk + tr at once
- Remembering that df has a header line, so data is line 2

**What's next:**
- Day 13: finish linux-cheatsheet.md

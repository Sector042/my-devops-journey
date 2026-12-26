## Day 11 — First bash scripts

**What I did:**
- Wrote hello.sh — prints name, date, whoami
- Wrote greet.sh — used variables
- Wrote ask.sh — used read for user input
- Wrote check.sh — used if/elif/else
- Wrote check_site.sh — checks if a website is up

**What clicked:**
- A script is just commands in a file, run all at once
- `#!/bin/bash` = shebang, tells Linux to use bash
- `$(command)` runs the command and inserts its output
- `$(( ))` does math
- `if [ condition ]; then ... fi` makes decisions
- `$1` is the first argument passed to the script

**What was hard:**
- Spaces in `[ "$x" -gt 10 ]` — required, easy to forget
- No spaces around `=` in variables — `name="value"` not `name = "value"`
- Remembering `chmod +x` before running

Comparison operators:

Operator	Meaning
-gt	greater than
-lt	less than
-eq	equal to
-ne	not equal to
-ge	greater than or equal
-le	less than or equal
Remember:

Spaces inside [ ] are REQUIRED: [ "$x" -gt 10 ]

No spaces around = in variables: name="value"

Always chmod +x before running a script

grep "text" > /dev/null — check for text, hide output

text

---

##  Three things to memorize from today

1. **`#!/bin/bash`** — every script starts with this
2. **`if [ "$x" -gt 10 ]; then ... fi`** — the if pattern (spaces matter!)
3. **`$1`** — first argument passed to the script

-

**What's next:**
- Day 12: scripting practice + piping

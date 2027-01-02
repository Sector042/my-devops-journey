# Linux Cheat Sheet

My personal notes from Week 1 of learning DevOps.

## Navigation

| Command | What it does |
|---|---|
| `pwd` | Show where I am |
| `cd ~` | Go to home folder |
| `cd ..` | Go up one level |
| `cd folder` | Go into a folder |
| `ls` | List files |
| `ls -l` | List with details (permissions, size, date) |
| `ls -a` | List including hidden files |

## Files and folders

| Command | What it does |
|---|---|
| `mkdir` | Make a folder |
| `touch` | Make an empty file |
| `cp` | Copy a file |
| `mv` | Move or rename a file |
| `rm` | Delete a file (permanent!) |
| `rmdir` | Delete an empty folder |

## Reading and editing

| Command | What it does |
|---|---|
| `cat` | Print the whole file |
| `less` | Scroll through a file (`q` to quit) |
| `head` | First 10 lines |
| `tail` | Last 10 lines |
| `nano` | Edit a file (`Ctrl+O` save, `Ctrl+X` exit) |

## Permissions

| Number | Symbolic | Use for |
|---|---|---|
| `644` | `-rw-r--r--` | Normal files |
| `755` | `-rwxr-xr-x` | Scripts, folders |
| `600` | `-rw-------` | Private files |

| Command | What it does |
|---|---|
| `chmod +x file` | Make a file executable |
| `chmod 644 file` | Set standard file permissions |

## Searching

| Command | What it does |
|---|---|
| `find . -type f -size 1033c` | Find files by size and type |
| `find / -user X 2>/dev/null` | Search whole system, hide errors |
| `grep "word" file` | Search inside a file for text |
| `strings file` | Pull readable text from binary |
| `sort file` | Sort lines |
| `uniq -u` | Show only unique lines |

## The pipe `|`

Sends output of one command into the next.

```bash
cat file.txt | grep "error" | sort | uniq -c
Reads as: "show the file, keep only errors, sort them, count duplicates."

Things I learned the hard way
rm has no undo. No trash can. Be careful.

cat - doesn't work — use cat ./- for files named -.

Filenames with spaces need quotes: cat "my file.txt"

Hidden files start with a dot. Use ls -a to see them.

2>/dev/null throws away error messages — useful when find gets noisy.

Never chmod 777. Ever.

# Git Learning

I am learning version control with Git.
Git tracks changes to files and allows me to maintain project history.


# Git Commands

git status
git add
git commit
git log
git push
GitHub is a remote hosting platform for Git repositories.


# Branch Learning

I am practising Git branches.
This change is currently on the testing branch.

# GIT VERSION CONTROL

Git is a version control system used to track changes in files and manage project history.

GitHub is an online platform for hosting Git repositories.

## 1. Basic Git Commands

| Command | Function |
|---|---|
| `git init` | Initializes a new Git repository. |
| `git status` | Shows the current state of the repository. |
| `git log` | Displays commit history. |
| `git log --oneline` | Displays commit history in a compact format. |
| `git diff` | Shows changes that have not been staged. |
| `git diff --staged` | Shows changes that have been staged. |

## 2. Staging and Committing

| Command | Function |
|---|---|
| `git add filename` | Stages a specific file. |
| `git add .` | Stages all changes in the current directory. |
| `git commit -m "message"` | Saves staged changes as a commit. |
| `git restore --staged filename` | Removes a file from staging without deleting its changes. |
| `git restore filename` | Discards unstaged changes and restores the last committed version. |

**Basic workflow:**
```bash
git status
git add .
git commit -m "Describe your changes"
```

## 3. Local and Remote Repositories

- **Local repository:** The Git repository on your computer.
- **Remote repository:** A copy of your repository hosted online, usually on GitHub.
- **origin:** The default nickname for a remote repository.

| Command | Function |
|---|---|
| `git remote -v` | Displays configured remote repositories. |
| `git remote add origin URL` | Connects a local repository to a remote repository. |
| `git clone URL` | Downloads an existing remote repository to your computer. |

## 4. Pushing and Pulling

| Command | Function |
|---|---|
| `git push` | Uploads local commits to the remote repository. |
| `git push -u origin main` | Pushes the main branch and sets its upstream tracking branch. |
| `git pull` | Downloads and integrates changes from the remote repository. |

**Remember:**
- `push` = Local → Remote.
- `pull` = Remote → Local.

## 5. Branch Creation and Switching

A branch is an independent line of development that allows you to work on changes without directly affecting another branch.

| Command | Function |
|---|---|
| `git branch` | Lists local branches. |
| `git branch testing` | Creates a branch named testing. |
| `git switch testing` | Switches to an existing branch. |
| `git switch -c testing` | Creates and switches to a new branch. |

The `*` symbol in `git branch` identifies the currently active branch.

## 6. Merging and Deleting Branches

| Command | Function |
|---|---|
| `git merge testing` | Merges the testing branch into the current branch. |
| `git branch -d testing` | Deletes the local testing branch if it has been safely merged. |
| `git branch -D testing` | Force-deletes a local branch, even if it has unmerged changes. |

**Typical merging workflow:**
```bash
git switch main
git merge testing
git push
git branch -d testing
```

**Important:**
- Merge a branch while positioned on the branch that should receive the changes.
- Deleting a merged branch does not delete its changes from the branch it was merged into.
- `git branch -d` deletes a local branch, not the remote branch.

## 7. Git Workflow Summary

```text
EDIT FILES
    ↓
git status
    ↓
git add .    ↓
git commit -m "message"
    ↓
git push
    ↓
CHANGES UPLOADED TO GITHUB
```



TEXT AND DATA TOOLS
|                        pipe: send the output of one command into the next
sort                     put lines in order
uniq                     find repeated or unique lines (sort first!)
tr 'A-Za-z' 'N-ZA-Mn-za-m'    ROT13 decode
tr 'a-z' 'A-Z'                lowercase to uppercase
base64 -d file           decode Base64
xxd -r file > out        turn a hex dump back into binary
COMPRESSION AND ARCHIVES
gzip -d file.gz          decompress gzip (needs the .gz ending)
bzip2 -d file.bz2        decompress bzip2 (needs the .bz2 ending)
tar -tf file             list what's inside an archive
tar -xf file             extract an archive
Loop for unknown data: file -> pick tool -> unpack -> file again -> repeat

NETWORK AND REMOTE
ssh user@host -p PORT        log in to another machine
ssh -i keyfile user@host     log in with a private key instead of a password
scp -P PORT user@host:file dest    copy a file over SSH
nc host port                 connect to a service on a port
Ports: 22 SSH | 80 HTTP | 443 HTTPS

REMEMBER
- Base64 and ROT13 are encoding, NOT encryption. Anyone can reverse them.
- Trust file, not the filename.
- A private key is my identity, so only I may read it (chmod 600).
- Filename with spaces: use quotes. Filename starting with a dash: use ./
- Error message first: read it slowly, search the exact text.


Level	Command	What it does
10 → 11	base64 -d file	Decode base64
11 → 12	cat file | tr 'A-Za-z' 'N-ZA-Mn-za-m'	ROT13 decode
12 → 13	xxd -r, file, gzip -d, bzip2 -d, tar -xf	Hex → binary → decompress repeatedly
13 → 14	ssh -i keyfile user@host	Log in with an SSH key
14 → 15	echo "data" | nc host port	Send data to a network port


## Processes and system

| Command | What it does |
|---|---|
| `ps aux` | List all running processes |
| `ps aux \| grep name` | Find a specific process |
| `top` | Live process view (`q` to quit) |
| `htop` | Nicer live view (`q` to quit, `F9` to kill) |
| `sleep 300 &` | Start a process in the background |
| `kill <PID>` | Stop a process politely |
| `kill -9 <PID>` | Force-stop a process (last resort) |
| `df -h` | Show disk space |
| `free -h` | Show memory usage |

### Server troubleshooting checklist

1. `df -h` — is the disk full?
2. `free -h` — is memory exhausted?
3. `htop` — is something eating CPU?
4. `ps aux` — what's running?
5. `kill <PID>` — stop the offender (then `kill -9` if needed)


## Bash scripting basics

| Thing | What it does |
|---|---|
| `#!/bin/bash` | Shebang — run this file with bash |
| `chmod +x script.sh` | Make script executable |
| `./script.sh` | Run the script |
| `name="value"` | Set a variable (no spaces around =) |
| `$name` | Read the variable |
| `$(command)` | Run command, insert its output |
| `$((age + 10))` | Do math |
| `read name` | Wait for user input, store in $name |
| `$1` | First argument passed to script |
| `-z "$site"` | True if variable is empty |
| `exit 1` | Stop script with error code |
| `echo "text"` | Print text |

### if statement

```bash
if [ "$x" -gt 10 ]; then
    echo "big"
elif [ "$x" -eq 10 ]; then
    echo "ten"
else
    echo "small"
fi



## Pipes, awk, tr

| Command | What it does |
|---|---|
| `cmd1 \| cmd2` | Send output of cmd1 into cmd2 |
| `ls -l \| head -5` | First 5 lines of ls output |
| `ls -l \| wc -l` | Count lines of ls output |
| `ls -l \| grep ".sh"` | Filter lines containing ".sh" |
| `df -h \| tail -3` | Last 3 lines of df output |
| `df -h / \| awk 'NR==2 {print $5}'` | Use% of / (line 2, column 5) |
| `awk '{print $1}'` | Print first column |
| `awk 'NR==2 {print $5}'` | Print column 5 of line 2 |
| `echo "48%" \| tr -d '%'` | Remove % character → "48" |
| `usage=$(df -h / \| awk 'NR==2 {print $5}' \| tr -d '%')` | Store usage as plain number |
| `ls -lhS ~ \| head -6` | 5 largest files in home dir |
| `ls *.sh 2>/dev/null \| wc -l` | Count .sh files (hide errors) |

**Remember:**
- `NR==2` = line 2 (line 1 is usually a header)
- `$5` = 5th column (count: 1 2 3 4 5)
- `tr -d 'x'` = delete character x
- `2>/dev/null` = throw away error messages


## Networking: curl

`curl` is used to communicate with servers and inspect HTTP responses.

| Command | Purpose |
|---|---|
| `curl https://example.com` | Retrieve webpage content. |
| `curl -I https://example.com` | Display HTTP response headers. |
| `curl -IL https://example.com` | Display headers and follow redirects. |
| `curl -v https://example.com` | Show detailed connection and communication information. |
| `curl -o file.html https://example.com` | Save response content to a file. |
| `curl -L https://example.com` | Follow HTTP redirects. |

### Common HTTP status codes

- `200` — Successful request.
- `301` — Permanent redirect.
- `302` — Temporary redirect.
- `400` — Bad request.
- `401` — Unauthorized.
- `403` — Forbidden.
- `404` — Not found.
- `500` — Internal server error.
- `502` — Bad gateway.
- `503` — Service unavailable.
- `504` — Gateway timeout.

### Common ports

- `22` — SSH
- `53` — DNS
- `80` — HTTP
- `443` — HTTPS
- `3306` — MySQL
- `5432` — PostgreSQL

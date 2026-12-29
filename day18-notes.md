# Day 18: Branching

## What I learned
- A branch is a movable pointer to a commit. It lets me work separately without touching main.
- Teams use branches for parallel work and so that main stays stable until changes are reviewed.

## Commands
- git switch -c <name>: create a branch and switch to it in one command
- git branch: list branches (the * shows where I am)
- git switch main / git switch <branch>: move between branches

## What I saw
I created add-networking-notes and committed networking-notes.md on it. When I switched back to main, the file was not there. When I switched back to the branch, it returned. Switching branches makes my folder match that branch's latest commit.

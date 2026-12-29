# Day 16: GitHub

## What I learned
- GitHub hosts a copy of my repo online. This is the remote repo (called origin).
- My Ubuntu folder is the local repo. They are two separate copies.

## Commands
- git remote add origin <url>: connects my local repo to the one on GitHub
- git push: uploads my local commits to GitHub
- git pull: downloads changes from GitHub into my local repo

## Key idea
git commit saves to my LOCAL repo only. A commit only reaches GitHub after git push.

## Security note
GitHub does not accept my account password for pushes over HTTPS. It needs a personal access token. Never paste the token into a repo, a notes file or a chat.

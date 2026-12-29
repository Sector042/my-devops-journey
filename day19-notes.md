# Day 19: Pull Requests

## What I did
- Pushed my branch with: git push --set-upstream origin add-networking-notes
- Opened a pull request on GitHub (base: main, compare: add-networking-notes).
- Read the Files changed tab, then merged the PR myself.
- Back in the terminal: git switch main, then git pull. The new file appeared and the log showed the merge commit.

## Merge options GitHub offered
- Create a merge commit: keeps all commits and adds a commit that joins the histories
- Squash and merge: combines the branch's commits into one commit on main
- Rebase and merge: replays the commits onto main in a straight line

## Lessons
- A PR description should say what changed and why, not just repeat the title.
- git pull said "Fast-forward": my local main had not changed, so Git just moved it forward.

# Day 20: Git Review

## Questions I answered in my own words
- Branch: a pointer to a commit that lets me work in isolation so main stays stable.
- git add vs git commit: add picks what goes into the next snapshot, commit saves that snapshot locally.
- git commit vs git push: commit saves to my local repo, push uploads commits to the remote repo on GitHub.

## Undoing a mistake
git restore --staged <file> takes a file out of the staging area. It does not delete the file or change its contents.

## Tidy-up
After a branch is merged, delete it: git branch -d <branch>

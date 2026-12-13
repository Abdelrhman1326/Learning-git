# GitHub

## Cloning a repo

```bash
git clone <REMOTE-REPO-URL>
```

## Adding, updating and listing remotes

```bash
git remote add origin <REMOTE-REPO-URL>       # add a remote named origin
git remote set-url origin <REMOTE-REPO-URL>   # change its URL
git remote -v                                 # list remotes and their URLs
```

## Adding multiple remotes

We can add more than one remote, but each needs its own name. `origin` is the name usually given to the main one.

```bash
git remote add origin <GITHUB-URL>
git remote add gitlab <GITLAB-URL>
```

To update or delete a remote, we specify its name:

```bash
git remote set-url origin <NEW-URL>   # change the URL of origin
git remote remove gitlab              # delete gitlab
git remote remove origin              # delete origin, now we have no remotes
git remote add origin <NEW-URL>       # add it again
```

## Pushing to a remote branch

```bash
git push -u origin <BRANCH-NAME>   # first push of each new branch
git push                           # later: pushes the current branch to its linked remote branch
```

## Squash and Merge

If we want to merge a branch but keep the history clean, we can squash all its commits into one:

```bash
git checkout main
git merge --squash dev                  # brings all the changes, staged but not committed
git commit -m "new feature implemented" # saved as one commit
git push
```

`dev` keeps its own commits. Git won't see it as merged, so deleting it needs `git branch -D dev`.

## Squash and Merge Through a Pull Request
When contributing through a PR, we don't need to squash the branch beforehand. GitHub/GitLab can squash all commits from the PR into a single commit when merging it into the target branch.

The source branch retains its original history.

## Amending the Last Commit
Sometimes we make a commit and then realize we forgot to include some changes. Instead of creating another commit and squashing later, we can add those changes to the previous commit using --amend.

```bash
git add filename
git commit --amend --no-edit
```
This adds the newly staged changes to the previous commit without changing its commit message.
`--no-edit` tells Git to keep the previous commit message unchanged when amending a commit, if we want to update the commit message we can put 
a new message instead of --no-edit: git commit --amend -m "new commit comment"

**Back to:** [Index](../README.md)

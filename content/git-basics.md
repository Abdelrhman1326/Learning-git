# Git Basics

Git saves our project as snapshots, so we can see what changed, and go back when something breaks.

First we tell Git who we are, because this is attached to every commit we make:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Commits

A snapshot is called a **commit**.

Unchanged files are not stored again, Git just makes a reference to the copy it already has:

```Plaintext
Commit 1:  [ main.c v1 ]  [ utils.c v1 ]
                                ^
                                | unchanged, so we point to the same copy
Commit 2:  [ main.c v2 ]  [ utils.c ---]
```

## The Three Areas

- **Working directory:** the normal folders and files, where we edit our code.
- **Staging area:** the changes we selected with `git add` but haven't committed yet.
- **`.git` directory:** Git's internal database, which stores commits, history and other repository data.

```Plaintext
[ Working directory ] --git add--> [ Staging area ] --git commit--> [ .git ]
```

## Creating a Repository

```bash
git init                      # creates the .git directory
git status                    # shows untracked and uncommitted files
git add filename              # stage a file
git commit -m "add filename"  # save the snapshot
```

## Unstaging and Discarding

Sometimes we stage a file by mistake. To remove it from the staging area but keep our edits:

```bash
git restore --staged filename
```

And if the edits themselves are the mistake, we can throw them away:

```bash
git restore filename
```

This brings back the staged version of the file. If nothing is staged for it, that is the same as the latest commit.

Be careful! Discarded changes were never committed, so Git usually can't bring them back.

## History

```bash
git log         # all commits
git log -2      # the latest two commits only
git log -p      # commits + the code differences
git log -p -2   # both together
```

## Going Back to a Previous Commit

First we run `git log` and copy the hash of the commit we want, then:

```bash
git checkout commitHash   # look at the old commit
git checkout main         # come back to the latest one
```

While we are on an old commit we are in a **detached HEAD** state. It's fine for looking around.

But what if we want the old commit to become the latest one? We use `reset`:

```bash
git reset commitHash          # keeps our changes in the working directory
git reset --hard commitHash   # throws them away
```

```Plaintext
Before:  A --- B --- C   <- main
After:   A               <- main   (git reset A)
```

Be careful with `--hard`, it deletes uncommitted changes to tracked files. Also avoid resetting commits we already pushed.

## Tags

Commit hashes are hard to remember, so we can give a commit a name, which is called a **tag**:

```bash
git tag -a TagName -m "description"              # tags the latest commit
git tag -a TagName commitHash -m "description"   # tags a specific commit
```

The tag shows up in `git log`, and we can use it anywhere we use a hash:

```bash
git checkout TagName
git reset TagName
git reset --hard TagName
```

**Remember:** `checkout` moves us to look at a commit, `reset` moves the branch itself.

---

**Back to:** [Index](../README.md) · **Next:** [Branching and Merging](branching-and-merging.md)

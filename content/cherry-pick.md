# Cherry-Pick

Suppose we are building a feature on `feature-branch`, and on the way we fix a critical production bug. We want that fix on `main` now, but the feature is not ready to merge. This is where **cherry-pick** comes in.

## What is Cherry-Pick?

`git cherry-pick` takes **one commit** from another branch and applies its changes to the branch we are on. The other commits stay where they are.

Before:

```Plaintext
A --- B --- C              <- main
       \
        D --- E --- F      <- feature-branch   (E is the bug fix)
```

After:

```Plaintext
A --- B --- C --- E'       <- main
       \
        D --- E --- F      <- feature-branch
```

`E'` is a **new commit**: same changes as `E`, but a different hash, because it has a different parent.

## Steps

```bash
git log feature-branch --oneline   # 1. find the hash of the fix
git checkout main                  # 2. stand on the branch that needs it
git cherry-pick commitHash         # 3. copy the commit
```

## Without Committing

Sometimes we want to edit the changes before they become a commit:

```bash
git cherry-pick --no-commit commitHash
```

The changes are applied and **staged**, but not committed. We make our edits, then:

```bash
git add .
git commit -m "fix checkout bug"
```

## Conflicts

A cherry-pick can conflict too. We fix the file, then:

```bash
git add filename
git cherry-pick --continue   # or: git cherry-pick --abort
```

## Practice

**A bug is fixed on `dev`, bring only that fix to `main`.**

```bash
git checkout -b dev
# fix the bug
git commit -am "fix bug"
# start the unfinished feature
git commit -am "start new feature"

git log --oneline               # copy the hash of "fix bug"
git checkout main
git cherry-pick commitHash
git log --all --decorate --oneline --graph
```

**Remember:** merge brings the whole branch, cherry-pick copies only the commit we choose.

---

**Back to:** [Index](../README.md) · **Previous:** [Conflicts, Rebase, and Stash](rebase-and-stash.md)

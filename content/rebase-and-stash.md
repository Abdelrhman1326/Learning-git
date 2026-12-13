# Conflicts, Rebase, and Stash

We can now branch and merge. But what happens when two branches fight over the same line, or when we have to leave our work half done?

*Adapted from "Lab 3" (System Analysis and Design) by Sahar Saber, Ahmed Hatem and Saif AlDeen Sameh.*

## A Conflict Example

On `main`, we make `my_sum()` take three numbers. On `math-feature`, we rename it to `sum()`. Both changed the same line:

```Plaintext
base:          int my_sum(int a, int b)
main:          int my_sum(int a, int b, int c)
math-feature:  int sum(int a, int b)
```

```bash
git checkout main
git merge math-feature   # CONFLICT
```

Git can't know which one we want, so we write the final version ourselves. Here we want both changes:

```cpp
int sum(int a, int b, int c)
```

Then we delete the conflict markers, mark it as resolved, and commit:

```bash
git add filename
git commit
```

Don't forget the places that call the function, they need the new name too!

## Deleting Branches

After merging, we don't need the feature branch anymore:

```bash
git branch -d math-feature   # safe: refuses if the work is not merged
git branch -D math-feature   # force: deletes it anyway
```

We can't delete the branch we are standing on. And be careful with `-D`, unmerged commits can be lost.

## Rebase

Suppose we are adding a Black Friday discount on its own branch, and meanwhile `main` gets a cleanup commit:

```Plaintext
A --- B --- C       <- main
       \
        D --- E     <- discount
```

Merging works, but it creates a merge commit, and with many people the history gets hard to read. Instead we can **rebase**: replay our commits on top of `main`.

```bash
git checkout discount    # stand on the branch we want to move
git rebase main
```

```Plaintext
A --- B --- C               <- main
             \
              D' --- E'     <- discount
```

`D'` and `E'` are **new commits** with new hashes. Now there is a direct path, so the merge is a fast-forward:

```bash
git checkout main
git merge discount
```

If there is a conflict during the rebase, we fix the file, then:

```bash
git add filename
git rebase --continue    # or: git rebase --abort
```

We might have to do this once for each replayed commit.

## Merge or Rebase?

- **Merge:** keeps the real history, safe on shared branches.
- **Rebase:** gives a straight history, but rewrites commits. Use it on our own local branches.

Never rebase commits that other people already have, it breaks their copies.

## Stash

Sarah is halfway through the discount feature, and an urgent checkout bug appears on `main`. She doesn't want to commit unfinished code. This is where **stash** comes in:

```bash
git stash                # put the changes aside
git checkout main
# fix the bug, commit, push
git checkout discount
git stash pop            # bring the changes back
```

```bash
git stash list    # show all stashes
git stash apply   # restore, and keep it in the list
git stash drop    # delete without restoring
git stash pop     # restore, and remove it from the list
```

`git stash` skips new untracked files. To include them: `git stash -u`.

## Practice

**1. Set up a repository that ignores `comments.txt`.**

```bash
mkdir practice && cd practice
git init
touch .gitignore comments.txt
echo "comments.txt" >> .gitignore
```

**2. Create `main.cpp`, commit it, then create `dev` and `testing`. Delete `testing`.**

```bash
# write main.cpp with a cout line
git add .
git commit -m "add main"
git branch dev
git branch testing
git branch -d testing
```

**3. Change the same `cout` line on both branches.**

```bash
# on main: print "git is fun edited by main"
git commit -am "edit from main"
git checkout dev
# on dev: print "git is fun edited by dev"
git commit -am "edit from dev"
git log --all --oneline --decorate --graph
```

**4. Rebase `dev` onto `main`, resolve the conflict, then merge.**

```bash
git rebase main
# fix main.cpp
git add main.cpp
git rebase --continue
git checkout main
git merge dev            # fast-forward
git log --all --oneline --decorate --graph
```

**Remember:** merge joins two histories, rebase moves our commits, and stash puts work aside for later.

---

**Back to:** [Index](../README.md) · **Previous:** [Branching and Merging](branching-and-merging.md)

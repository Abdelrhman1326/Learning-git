# Branching and Merging

Suppose we have an idea for a new feature, but we're not sure it will work, and we don't want to break the code that already works. This is where branches come in.

## What is a Branch?

A **branch** is just a lightweight movable pointer to a commit. When we commit, the pointer moves forward to the new commit.

```bash
git branch dev                                 # create a branch
git branch                                     # list branches, * marks the current one
git log --all --decorate --oneline --graph     # draw the history
```

The default branch is called `main` (or `master` in some setups).

## HEAD

So how does Git know which branch we're on? It keeps a special pointer called **HEAD**.

`git branch dev` creates the pointer, but HEAD does **not** move to it:

```Plaintext
A --- B   <- main <- HEAD
      ^
      dev
```

To switch, we check it out:

```bash
git checkout dev   # or: git switch dev
```

```Plaintext
A --- B   <- main
      ^
      dev <- HEAD
```

Now new commits move `dev` and HEAD, while `main` stays where it is.

If HEAD points to a commit instead of a branch, it's called a **detached HEAD**.

## Fast-Forward Merge

We like the changes in `dev`, and want them in `main`:

```Plaintext
A --- B           <- main
       \
        C --- D   <- dev
```

We go to the branch that **receives** the changes, then merge:

```bash
git checkout main
git merge dev
```

There is a direct path from `main` to `dev`, so Git just moves the pointer forward. No new commit, and `dev` is not affected.

```Plaintext
A --- B --- C --- D   <- main, dev
```

## Three-Way Merge

But what if both branches have new commits?

```Plaintext
A --- B --- C --- D   <- main
       \
        E --- F       <- math-feature
```

Now there is no direct path, so Git looks at three commits:

- **Base:** where the branches split (`B`).
- The last commit of `main` (`D`).
- The last commit of `math-feature` (`F`).

Then it creates a new **merge commit** (`M`) with two parents:

```Plaintext
A --- B --- C --- D --- M   <- main
       \               /
        E ----------- F     <- math-feature
```

```bash
git checkout main
git merge math-feature
```

How does Git choose between the versions?

Case 1:
The **base** was:
```c++
int age = 20;
```
**main** is:
```c++
int age = 20; // no change
```
**math-feature** is:
```c++
int age = 25; // changed
```
In this case **math-feature** version will be chosen since it has the latest update.

Case 2:
The **base**:
```c++
int age = 20;
```
**main** is:
```c++
int age = 25; // changed
```
**math-feature** is:
```c++
int age = 20; // no change
```
In this case **main** version will be chosen since it has the latest update.

Case 3:
Both branches made the same change in the code:
The **base**:
```c++
int age = 20;
```
**main** is:
```c++
int age = 25; // changed
```
**math-feature** is:
```c++
int age = 25; // changed
```
In this case both branches are changed but no conflict arised, so **math-feature** is merged normally to main.

Case 4 (CONFLICT):
Both branches made a change in the code:
**base** was:
```c++
int age = 20;
```
**main** is:
```c++
int age = 25; // changed
```
**math-feature** is:
```c++
int age = 30; // changed
```

Result: **CONFLICT**, git can't determine which version should be chosen while merging.

So not every three-way merge causes a conflict. But we should still test the code after merging.

## Conflicts

When both branches change the same lines differently, Git can't choose, so it asks us:

```Plaintext
<<<<<<< HEAD
our version
=======
their version
>>>>>>> math-feature
```

We edit the file, delete the markers, then:

```bash
git add filename
git commit
```

Or cancel the whole merge with `git merge --abort`.

## Ignoring Files

Some files shouldn't be tracked at all, like build output, logs and personal settings. We list them in a `.gitignore` file:

```bash
touch .gitignore            # macOS, Linux, Git Bash
New-Item .gitignore         # Windows PowerShell
```

```gitignore
build/
*.log
*.tmp
```

We commit `.gitignore` so the whole team gets the same rules.

Note that it does nothing for files Git already tracks. To stop tracking one, without deleting it: `git rm --cached filename`, then commit.

## Practice

**1. Create `dev` and `math-feature`, then list them.**

```bash
git branch dev
git branch math-feature
git branch
```

**2. Change something on `dev`, commit it, and merge it into `main`.**

```bash
git checkout dev
# edit a file
git add .
git commit -m "update code"
git checkout main
git merge dev            # fast-forward
```

**3. Add a sum function on `math-feature`, then merge it into `main`.**

```bash
git checkout math-feature
# add the function
git add .
git commit -m "add sum function"
git checkout main
git merge math-feature   # three-way merge
```

**4. Merge `main` into the other two branches. What type of merge happens?**

```bash
git checkout dev
git merge main
git checkout math-feature
git merge main
```

Both are **fast-forward**, because `main` already contains their commits. All three branches now point to the same commit.

**Remember:** a branch is only a pointer, and merging always changes the branch we are standing on.

---

**Back to:** [Index](../README.md) · **Previous:** [Git Basics](git-basics.md) · **Next:** [Conflicts, Rebase, and Stash](rebase-and-stash.md)
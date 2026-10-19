# Git Fundamentals: Local Changes, History, and Internals

## 1. Git vs GitHub

- **Git** is a distributed version control system. It records project history and helps developers work with versions, branches, and merges.
- **GitHub** is a hosting and collaboration platform for Git repositories.
- A **local repository** lives on your computer.
- A **remote repository** is hosted elsewhere, for example on GitHub.
- A local commit does not automatically appear on GitHub. You normally push commits to the remote.

## 2. Cloning a repository

```bash
git clone <repository-url>
```

Cloning creates a local repository and downloads the available project history and files. It also configures a remote named `origin` by default.

If the remote repository has no commits, there may be no project history or tracked files to check out yet, even though the local repository and remote configuration are created.

Useful checks:

```bash
git remote -v
git branch -vv
```

- `git remote -v` displays configured remote URLs.
- `git branch -vv` shows local branches and their upstream-tracking information.

## 3. The working tree, index, commits, and remote

Git changes move through these areas:

1. **Working tree** — files as they currently exist on disk.
2. **Staging area (index)** — the exact file state prepared for the next commit.
3. **Local repository history** — commits already recorded.
4. **Remote repository** — a separate destination for pushed commits, such as GitHub.

Typical flow:

```text
Edit file
   |
   v
Working tree
   | git add
   v
Staging area (index)
   | git commit
   v
Local commit history
   | git push
   v
Remote repository
```

## 4. Inspecting changes

### Repository state

```bash
git status
```

Reports untracked files, unstaged modifications, staged changes, and the current branch's relationship to its upstream when configured.

### Unstaged changes

```bash
git diff
```

Compares the working tree with the index. It shows edits that have not been staged.

### Staged changes

```bash
git diff --staged
```

Compares the index with `HEAD` (normally the current commit). It shows what the next commit would include.

### Commit history

```bash
git log --oneline
git log --oneline --decorate --all --graph
```

The second command also shows decorations such as branch names and a graph of reachable commit history.

## 5. What `git add` actually does

```bash
git add README.md
```

`git add` stages the file contents **as they exist when the command runs**. It does not create a commit and does not automatically stage later edits.

Example:

1. Edit `README.md`.
2. Run `git add README.md` — the first edit is staged.
3. Edit `README.md` again without another `git add` — the new edit is unstaged.

The same file can appear in both sections of `git status`:

```text
Changes to be committed:
  modified: README.md

Changes not staged for commit:
  modified: README.md
```

This is expected: the index holds an earlier snapshot while the working tree has newer contents. Run `git add README.md` again to stage the latest contents.

## 6. File states: untracked to pushed

- **Untracked** — the file is not currently tracked by Git.
- **Modified** — a tracked file differs from the version Git compares it against.
- **Staged** — its current state has been added to the index for the next commit.
- **Committed** — staged content has been recorded in a local commit.
- **Pushed** — commits containing that snapshot have been sent to the remote.

Editing a previously committed file does **not** make it untracked again; it normally becomes modified.

## 7. What `git commit` includes

```bash
git commit -m "docs: update README"
```

A commit records the state represented by the index. It does not automatically include later unstaged edits, even if they are in the same file.

Before committing, use `git status` and `git diff --staged` to inspect what will be recorded. A commit is local until you push it.

## 8. What `git push` does

```bash
git push
```

`git push` sends local commits to a configured remote branch. It does **not** upload arbitrary uncommitted changes from the working tree or index.

If you edit a file and run `git push` without staging and committing, there is no new commit containing that edit to send. The remote will not receive the change; Git may say `Everything up-to-date` while `git status` still reports a modified file.

A careful sequence is:

```bash
git status
git diff
git add README.md
git diff --staged
git commit -m "docs: update README"
git push
```

## 9. Upstream tracking and the `origin/main` message

A message such as:

```text
Your branch is based on 'origin/main', but the upstream is gone.
```

means the local branch's upstream configuration refers to a remote-tracking branch Git cannot currently find. The remote branch may not exist, or the tracking reference/configuration may be stale. It does not mean the local commit is broken.

After checking the remote URL and branch names, a first push commonly uses:

```bash
git push -u origin main
```

The `-u` option sets upstream tracking for future pushes and pulls. Check `git remote -v` and `git branch -vv` first rather than assuming the branch is named `main`.

## 10. Branches are references to commits

A branch is a **movable reference** naming a commit, not a separate copy of the project files.

```bash
git branch feature
git switch feature
# or create and switch in one step:
git switch -c feature
```

- `git branch feature` creates a branch at the current commit but does not switch to it.
- `git switch feature` moves the working context to that branch.
- `git switch -c feature` creates and switches to the new branch.
- Creating a branch does not create a commit or a remote branch.

Normally, `HEAD` symbolically points to the current local branch, and that branch points to a commit:

```text
HEAD -> refs/heads/main -> C2 -> C1
```

If you switch to `feature`, `HEAD` points to `refs/heads/feature`. When you commit on `feature`, that branch reference advances to the new commit; `main` stays where it was. If commits are made independently on both branches, their histories diverge.

## 11. Detached HEAD

In the usual state, `HEAD` points to a branch name. In a **detached HEAD** state, `HEAD` points directly to a commit instead of pointing symbolically to a branch.

You can enter this state by checking out a commit:

```bash
git switch --detach <commit-hash>
# Older equivalent:
git checkout <commit-hash>
```

You can inspect old commits and even create new commits while detached. However, no branch name automatically advances to keep track of those new commits. If you switch away, a detached commit may no longer be reachable from a branch and can eventually be garbage-collected.

If you want to keep work created while detached, create a branch while still at that commit:

```bash
git switch -c save-my-work
```

Useful diagnostics:

```bash
git status
git log --oneline --decorate --all --graph
git reflog
```

- `git status` indicates whether `HEAD` is detached.
- `git reflog` records recent movements of `HEAD` and local references, and can help locate commits that are no longer referenced by a branch.
- The reflog is a recovery aid, not a permanent backup; entries expire and unreachable objects can eventually be pruned.

## 12. Git's object model: blobs, trees, commits, and refs

Git represents a project snapshot using objects and references.

### Blob

A **blob** stores file content. It does not store the file name or directory path. Two files with identical content can refer to the same blob object.

### Tree

A **tree** represents a directory. It records entries such as names, file modes, and references to blobs or child trees. A root tree represents the top-level project snapshot.

### Commit

A **commit** points to a root tree and records metadata such as author, committer, message, and parent commit(s).

- A root commit has no parent.
- A normal commit usually has one parent.
- A merge commit usually has two or more parents.

Git history is therefore a graph of commits, not merely a list of file changes. Each commit identifies a complete project snapshot through its tree, while Git can reuse unchanged objects instead of duplicating all file contents for every commit.

### References and `HEAD`

A **ref** is a human-readable name pointing to an object, commonly a commit. Examples include:

- `refs/heads/main` — local branch reference.
- `refs/heads/feature` — another local branch.
- `refs/remotes/origin/main` — local remote-tracking reference representing the observed state of `origin/main`.

A local branch is a movable ref. A remote-tracking branch is also a local ref; it is not the remote server itself.

Normal state:

```text
HEAD -> refs/heads/main -> Commit C2 -> Commit C1
```

Detached state:

```text
HEAD -> Commit C1
```

### How a commit is made internally

At a high level:

1. Editing changes files in the working tree.
2. `git add` updates the index to represent the content selected for the next snapshot.
3. Git writes or reuses the required blob objects and builds tree objects representing the staged directory structure.
4. Git creates a commit object pointing to the root tree and its parent commit(s).
5. The current branch ref advances to the new commit (or, in detached state, `HEAD` advances directly).

Git is **content-addressed**: an object's identifier is derived from its type, size, and content. Identical object data in the same hash format yields the same identifier. Traditional repositories commonly use SHA-1; repositories can also be created with SHA-256. Git stores objects as loose objects or in packfiles under `.git/objects`.

### Commands to inspect internals

```bash
git symbolic-ref HEAD
git rev-parse HEAD
git cat-file -p HEAD
git ls-tree HEAD
git ls-files --stage
```

- `git symbolic-ref HEAD` prints the symbolic ref when `HEAD` points to a branch; it fails when `HEAD` is detached.
- `git rev-parse HEAD` prints the current commit ID.
- `git cat-file -p HEAD` displays the commit object's readable contents, including its tree and parent IDs.
- `git ls-tree HEAD` lists entries in the commit's root tree.
- `git ls-files --stage` shows index entries and their blob IDs.

## 13. Common interview checks

**Q: Does creating a branch copy all project files?**  
No. It creates a reference to an existing commit. The working tree changes when you switch branches.

**Q: Does `git branch feature` switch to the new branch?**  
No. Use `git switch feature` or `git switch -c feature`.

**Q: Can you commit while in detached HEAD?**  
Yes. The commit is created, but no branch automatically points to it. Create a branch before switching away if you want to preserve it safely.

**Q: Why doesn't a commit duplicate every file's content?**  
A commit points to a tree representing the snapshot. Git can reuse unchanged blobs and subtrees; objects are content-addressed.

**Q: What is the difference between a branch and a commit?**  
A commit is an object representing a snapshot plus history metadata. A branch is a movable reference to a commit.

**Q: Is `origin/main` the actual branch stored on GitHub?**  
It is a local remote-tracking ref recording the state last fetched from the remote. The actual remote branch lives on the remote repository.

## 14. Quick reference

| Command | Purpose |
| --- | --- |
| `git status` | Inspect current state |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git add <file>` | Stage the current contents of a file |
| `git commit -m "message"` | Create a local commit from staged changes |
| `git log --oneline --decorate --all --graph` | Inspect commit history and refs |
| `git remote -v` | Inspect remote URLs |
| `git branch -vv` | Inspect local branches and upstreams |
| `git branch <name>` | Create a branch without switching |
| `git switch <name>` | Switch branches |
| `git switch -c <name>` | Create and switch to a branch |
| `git switch --detach <hash>` | Check out a commit with detached HEAD |
| `git reflog` | Inspect recent local ref/HEAD movements |
| `git rev-parse HEAD` | Print current commit ID |
| `git cat-file -p HEAD` | Inspect the current commit object |
| `git ls-tree HEAD` | Inspect the commit's root tree |
| `git ls-files --stage` | Inspect index entries |
| `git push` | Send commits to the configured remote |
| `git push -u origin main` | Push `main` and set upstream tracking |

---

*These notes summarize the Git concepts covered so far. Add the next topic after its concepts have been understood and checked.*


## 15. Branching and merging commands

| Command | Purpose |
| --- | --- |
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git branch <name>` | Create a branch without switching to it |
| `git switch <name>` | Switch to an existing branch |
| `git switch -c <name>` | Create and switch to a branch |
| `git branch -d <name>` | Delete a local branch if Git considers it safely merged |
| `git branch -D <name>` | Force-delete a local branch |
| `git merge <branch>` | Merge the named branch into the current branch |
| `git merge --abort` | Abort an in-progress merge when possible |

### Merge direction matters

To merge `feature/payment` into `main`:

```bash
git switch main
git merge feature/payment
```

The **current branch is the destination**. If you switch to `feature/payment` and run `git merge main`, you merge `main` into the feature branch instead.

A **fast-forward merge** moves the destination branch forward when it has no divergent commits to reconcile. A **three-way merge** combines changes from the two branch tips using their common ancestor and may create a merge commit.

### Resolving merge conflicts

```bash
git status
# Edit conflicted files and remove conflict markers after resolving them
git add <resolved-file>
git commit
```

Resolve each conflicted file, stage the resolved result, and complete the merge if Git has not completed it automatically. To abandon the merge instead, use `git merge --abort` when possible. Be careful if you had uncommitted work before starting the merge.

## 16. Remote collaboration commands

| Command | Purpose |
| --- | --- |
| `git remote -v` | Show configured remote URLs |
| `git fetch origin` | Download remote updates without integrating them into the current branch |
| `git fetch --prune` | Fetch updates and remove stale remote-tracking references |
| `git pull` | Fetch and integrate updates into the current branch; behavior may use merge or rebase configuration |
| `git push` | Push local commits to the configured upstream |
| `git push origin main` | Push local `main` to the remote's `main` branch |
| `git push -u origin <branch>` | Push a branch and set its upstream |
| `git branch -vv` | Show local branches and their upstream-tracking relationships |
| `git branch --set-upstream-to=origin/main main` | Set local `main` to track `origin/main` |

### Fetch vs pull

- **`git fetch origin`** downloads remote updates and updates remote-tracking references, such as `origin/main`. It does not merge them into your current branch.
- **`git pull`** fetches updates and integrates them into your current branch, usually by fast-forwarding or merging. Depending on options/configuration, it can rebase instead.

To fetch, inspect remote commits, and then merge `origin/main` into your current feature branch:

```bash
git fetch origin
git log --oneline HEAD..origin/main
git switch feature/payment
git merge origin/main
```

This assumes `origin/main` is the intended source branch. The log command shows commits reachable from `origin/main` that are not reachable from the current `HEAD`.

### Push and upstream tracking

For a new branch:

```bash
git push -u origin feature/payment
```

The `-u` option sets upstream tracking, so later `git push` and `git pull` commands can usually omit the remote and branch names while you are on that branch.

An upstream is the remote-tracking branch a local branch follows by default. For example, local `feature/payment` may track `origin/feature/payment`. The name `origin/main` refers to a local remote-tracking reference, not a live branch object on GitHub.

If a push is rejected because the remote has commits you do not have, fetch and inspect the remote changes, integrate them appropriately, and then push again. Avoid force-pushing shared branches unless you understand the impact and have coordinated with collaborators.

## 17. Quick command checklist

```bash
# Branches and merging
git branch -a
git switch -c feature/payment
git switch main
git merge feature/payment

# Remote collaboration
git remote -v
git fetch origin
git log --oneline HEAD..origin/main
git pull
git push
git push -u origin feature/payment
git branch -vv
```

Use `git status` before and after operations when you are unsure what state the repository is in.

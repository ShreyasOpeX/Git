# Git Fundamentals: Local Changes to GitHub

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

## 3. The three places to understand

Git changes move through three main areas:

1. **Working tree** — the files as they currently exist on disk.
2. **Staging area (index)** — the exact changes prepared for the next commit.
3. **Local repository history (commits)** — snapshots already recorded in history.

The remote repository, such as GitHub, is a separate destination for commits.

Typical flow:

```text
Edit file
   |
   v
Working tree
   |  git add
   v
Staging area
   |  git commit
   v
Local commit history
   |  git push
   v
Remote repository (GitHub)
```

## 4. Commands for inspecting changes

### Check the repository state

```bash
git status
```

This reports changes such as untracked files, unstaged modifications, staged changes, and whether the current branch is ahead of or behind its upstream branch.

### See unstaged changes

```bash
git diff
```

This compares the working tree with the staging area. It shows edits that have not been staged.

### See staged changes

```bash
git diff --staged
```

This compares the staging area with the current commit (usually `HEAD`). It shows what the next commit would include.

### View commit history

```bash
git log --oneline
git log --oneline --decorate
```

These show a compact commit history; `--decorate` also displays helpful references such as branch names and `HEAD`.

## 5. What `git add` actually does

```bash
git add README.md
```

`git add` stages the file's contents **as they exist at the moment the command runs**. It does not create a commit and it does not continuously stage future edits.

Example:

1. Edit `README.md`.
2. Run `git add README.md` — the first edit is staged.
3. Edit `README.md` again without another `git add` — the new edit is unstaged.

The same file can then appear in both sections of `git status`:

```text
Changes to be committed:
  modified: README.md

Changes not staged for commit:
  modified: README.md
```

This is expected: the staging area contains an earlier snapshot, while the working tree contains newer contents.

Run `git add README.md` again to stage the latest contents too.

## 6. Tracked, modified, untracked, staged, committed

- **Untracked** — Git is not tracking this file in the current repository history/index.
- **Modified** — a tracked file has changes relative to the version Git is comparing against.
- **Staged** — changes are in the staging area and are prepared for the next commit.
- **Committed** — staged content has been recorded in a local commit.
- **Pushed** — commits have been sent to the remote repository.

Editing a file that was already committed does **not** make it untracked again. It normally appears as modified.

## 7. What `git commit` includes

```bash
git commit -m "docs: update README"
```

A commit records the content in the staging area. It does **not** automatically include later unstaged edits, even when those edits are in the same file.

For example, if the first edit is staged and a second edit is made afterward without staging it, the commit contains the staged version. The second edit remains in the working tree.

Before committing, use `git status` and `git diff --staged` to check what is about to be recorded.

## 8. What `git push` does

```bash
git push
```

`git push` sends local commits to the configured remote branch. It does **not** upload arbitrary uncommitted changes from the working tree or staging area.

If you edit `README.md` and immediately run `git push` without staging and committing, Git has no new commit containing that edit to send. The remote will not receive that change. You may see `Everything up-to-date`, while `git status` still reports the file as modified.

The full sequence is:

```bash
git status
git diff
git add README.md
git diff --staged
git commit -m "docs: update README"
git push
```

## 9. The `origin/main` upstream message

A message such as:

```text
Your branch is based on 'origin/main', but the upstream is gone.
```

means the local branch has upstream-tracking configuration referring to a remote-tracking branch that Git cannot currently find. This can happen when the remote branch does not exist yet or the tracking reference/configuration is stale. It does not mean the local commit itself is broken.

After confirming the remote URL and branch situation, a first push commonly uses:

```bash
git push -u origin main
```

The `-u` option sets the upstream tracking relationship for future pushes and pulls. Do not run this blindly if your branch or remote has a different name; inspect `git remote -v` and `git branch -vv` first.

## 10. Practical mental model

Remember these four commands:

- `git add` — prepare a snapshot of changes.
- `git commit` — record the staged snapshot in local history.
- `git push` — send commits to the remote.
- `git status` — inspect where your current changes stand.

A safe habit is to run `git status` before and after staging, committing, and pushing.

## Quick reference

| Command | Purpose |
| --- | --- |
| `git status` | Inspect current state |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git add <file>` | Stage the current contents of a file |
| `git commit -m "message"` | Create a local commit from staged changes |
| `git log --oneline` | View compact commit history |
| `git remote -v` | Inspect remote URLs |
| `git branch -vv` | Inspect local branches and upstreams |
| `git push` | Send commits to the configured remote |
| `git push -u origin main` | Push `main` and set upstream tracking |

---

*These notes cover the concepts practiced so far. Add new sections as the learning track progresses.*

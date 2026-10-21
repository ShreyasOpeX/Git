# Git Commands and SDE-1 Interview Guide

This guide extends the fundamentals notes with practical commands for undoing changes, rewriting or selecting history, recovering commits, inspecting changes, and answering common Git interview scenarios. Commands are shown for a typical repository; inspect `git status` before operations that can discard work.

## 1. Mental model: where does the change live?

```text
Working tree -- git add --> Index (staging area) -- git commit --> Local history
     ^                          |                                  |
     |                          | git restore --staged            | git push
     |                          v                                  v
     +---- git restore ---- Unstaged / staged state            Remote (GitHub)
```

- **Working tree**: files currently on disk.
- **Index**: the snapshot selected for the next commit.
- **Local history**: commits in your local repository.
- **Remote**: the shared repository and its branches.

Choose a command based on which layer you want to change. `restore` is primarily for file/index state; `reset` moves a branch and may change the index/working tree; `revert` records an inverse change as a new commit.

## 2. Undoing file changes: `git restore`

### Discard unstaged edits to a file

```bash
git status
git diff
git restore src/App.java
```

`git restore <file>` replaces the working-tree version with the version in the index. If the file has unstaged edits, those edits are discarded. This does not undo a commit.

### Unstage a file but keep its edits

```bash
git restore --staged src/App.java
```

This restores the index entry from `HEAD`, removing the file from the staged set while leaving the working-tree edits intact. It is the modern alternative to `git reset HEAD <file>` for this purpose.

### Discard all unstaged changes under the current directory

```bash
git restore .
```

Use this carefully: the unstaged edits to tracked files in the current directory and its descendants are discarded. It does not remove untracked files. Inspect `git diff` first.

## 3. Undoing commits: `git reset`

`git reset` moves the current branch reference to another commit. Its mode determines what happens to the index and working tree.

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

| Mode | Branch / HEAD | Index | Working tree | Typical use |
| --- | --- | --- | --- | --- |
| `--soft` | Moves back | Keeps changes staged | Keeps changes | Undo a local commit but retain its staged snapshot |
| `--mixed` (default) | Moves back | Resets to target commit | Keeps changes unstaged | Undo a local commit and keep edits for further work |
| `--hard` | Moves back | Resets to target commit | Resets tracked files to target | Discard local changes intentionally |

`HEAD~1` means the first parent of `HEAD`; it is commonly used to refer to the previous commit.

### Reset diagram

Before:

```text
main -> A -> B -> C (HEAD)
```

After `git reset --soft HEAD~1`:

```text
main -> A -> B (HEAD)       C is no longer at the branch tip
                           C's changes remain staged
```

**Safety:** `git reset --hard` can destroy uncommitted tracked-file changes. Resetting a commit that has already been pushed can also require rewriting remote history to synchronize. Avoid that on shared branches unless the team explicitly coordinates it. A reset is not a substitute for reverting a shared commit.

## 4. Safely undo a shared commit: `git revert`

```bash
git log --oneline
git revert <commit-hash>
git push
```

`git revert` creates a new commit whose changes reverse the selected commit. The original commit remains in history, so this is usually the right approach when a bad commit has already been pushed to a shared branch.

```text
Before:  A --- B --- C (main; C is bad)
After:   A --- B --- C --- R (main; R reverses C)
```

Reverting a merge commit may require specifying the mainline parent with `-m`; understand which side should be retained before doing so.

## 5. Temporarily shelve work: `git stash`

```bash
git stash
git stash -u
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}
git stash pop
git stash drop stash@{0}
```

- `git stash` saves tracked-file changes so you can switch context; untracked files are not included by default.
- `git stash -u` includes untracked files.
- `git stash list` lists saved entries.
- `git stash apply` reapplies an entry and keeps it in the stash list.
- `git stash pop` attempts to apply an entry and then removes it if the apply succeeds.
- `git stash drop` deletes a stash entry.

Stashing is temporary local storage, not a backup or a commit. Applying a stash can cause conflicts.

## 6. `merge` vs `rebase`

### Merge

```bash
git fetch origin
git switch feature/login
git merge origin/main
```

Merge integrates the named branch into the **currently checked-out branch**. A fast-forward is possible when the current branch has no divergent commits. If histories diverged, Git usually creates a merge commit after combining the changes.

### Rebase

```bash
git fetch origin
git switch feature/login
git rebase origin/main
```

Rebase replays commits from your current branch on top of the selected base, producing new commit IDs for the replayed commits. It is useful for a linear feature-branch history.

### Diagram

```text
Before:
      B1 --- B2  feature
     /
A ---+
     \--- M1 --- M2  main

Merge feature into main (conceptually):
A --- B1 --- B2 ------- G  main
 \--- M1 --- M2 -------/

Rebase feature onto main:
A --- M1 --- M2 --- B1' --- B2'  feature
```

The diagram is conceptual: actual merge topology depends on the common ancestor and branch direction.

| Comparison | Merge | Rebase |
| --- | --- | --- |
| What it does | Combines branch histories | Replays commits onto a new base |
| Commit IDs | Existing commits remain unchanged | Replayed commits receive new IDs |
| History | May include a merge commit | Usually linearizes the replayed sequence |
| Shared branch suitability | Usually safe for collaboration | Avoid rewriting commits others already depend on |

### Handle rebase conflicts

```bash
git status
# edit conflicted files and resolve conflict markers
git add <resolved-file>
git rebase --continue

# to cancel and return to the pre-rebase state:
git rebase --abort
```

Do not confuse `git merge --abort` with `git rebase --abort`; use the one matching the operation in progress.

## 7. Apply one commit: `git cherry-pick`

```bash
git switch feature/payment
git cherry-pick <commit-hash>
```

Cherry-pick applies the changes introduced by a selected commit to the current branch and normally creates a new commit. Use it when you need one specific fix from another branch without integrating that branch's entire history.

```text
fix branch:  A --- F
                    
target:      A --- B --- C  feature/payment

After cherry-picking F:
             A --- B --- C --- F'  feature/payment
```

`F'` is a new commit on the target branch; it is not the original commit object. The original commit remains on its original branch.

```bash
# Resolve conflicts, then:
git add <resolved-file>
git cherry-pick --continue

# Or cancel the cherry-pick:
git cherry-pick --abort
```

## 8. Recover lost-looking commits: `git reflog`

```bash
git reflog
git reflog --oneline
```

The reflog records recent local movements of `HEAD` and branch references. It can help find a commit after an accidental reset, rebase, or branch movement—even when the commit is no longer visible in ordinary `git log` output.

Example recovery pattern:

```bash
git reflog
# identify the correct earlier commit hash
git switch -c recovery-branch <commit-hash>
```

Creating a branch preserves the recovered commit under a named reference. Verify the commit before resetting anything else. Reflog entries are local and expire; reflog is a recovery aid, not a permanent backup.

| `git log` | `git reflog` |
| --- | --- |
| Shows reachable commit history for the selected refs | Shows recent local ref/HEAD movements |
| Useful for reading project history | Useful for recovering from local history mistakes |
| Does not normally show commits no longer reachable from listed refs | May show commits that are no longer reachable from a branch |

## 9. Everyday inspection and cleanup commands

| Command | Purpose / note |
| --- | --- |
| `git status` | Current branch and file state; run before and after risky operations |
| `git diff` | Unstaged changes: working tree compared with index |
| `git diff --staged` | Staged changes: index compared with `HEAD` |
| `git log --oneline` | Compact commit history |
| `git log --oneline --graph --decorate --all` | Graph of commits and visible refs |
| `git show <commit>` | Inspect a commit and its patch/metadata |
| `git blame <file>` | Show the commit/author associated with each line; not a judgment of fault |
| `git tag` | List tags |
| `git tag v1.0.0` | Create a lightweight tag at the current commit |
| `git push origin v1.0.0` | Push that tag to the remote |
| `git branch -d <name>` | Delete a local branch if Git considers it safely merged |
| `git branch -D <name>` | Force-delete a local branch |
| `git clean -n` | Preview removal of untracked files/directories |
| `git clean -fd` | Delete untracked files/directories; destructive, preview first |
| `git fetch --prune` | Fetch and remove stale remote-tracking references |

`git clean` does not remove tracked files. `git branch -D` can delete a branch whose commits are not merged; ensure the work is not needed first.

## 10. Comparison table: which command should I choose?

| Goal | Command | Important distinction |
| --- | --- | --- |
| Discard unstaged edits to a tracked file | `git restore <file>` | Does not undo a commit |
| Unstage while preserving edits | `git restore --staged <file>` | Keeps working-tree changes |
| Undo last local commit but keep changes staged | `git reset --soft HEAD~1` | Rewrites local branch position |
| Undo last local commit and keep changes unstaged | `git reset HEAD~1` | Default reset mode is `--mixed` |
| Discard tracked changes to match a commit | `git reset --hard <commit>` | Potentially destructive |
| Reverse a pushed/shared commit | `git revert <commit>` | Adds a new commit; preserves history |
| Temporarily put work aside | `git stash` | Local temporary storage, not a commit |
| Integrate another branch | `git merge <branch>` | Current branch is the destination |
| Replay current branch on a new base | `git rebase <base>` | Rewrites replayed commit IDs |
| Apply one selected commit | `git cherry-pick <commit>` | Creates a new commit on current branch |
| Find a commit after accidental reset | `git reflog` | Local recovery trail |

### Three high-value distinctions

1. **`restore` vs `reset`:** restore targets file/index contents; reset moves the current branch/`HEAD` and can also reset the index and working tree.
2. **`reset` vs `revert`:** reset moves the branch reference and can rewrite history; revert adds a new inverse commit.
3. **`merge` vs `cherry-pick`:** merge integrates branch history; cherry-pick applies selected commit changes.

## 11. Remote collaboration workflow

```bash
# Start a feature branch from an updated main
git switch main
git pull --ff-only origin main
git switch -c feature/my-feature

# Inspect, stage, commit
git status
git diff
git add <files>
git diff --staged
git commit -m "feat: describe change"

# Push the new branch and set upstream tracking
git push -u origin feature/my-feature
```

`git fetch` downloads remote updates without integrating them. `git pull` fetches and integrates them (by merge or rebase depending on options/configuration). `git push -u` sets the upstream so later pushes can usually use `git push`.

## 12. SDE-1 interview scenarios

### Scenario 1: A bad commit was pushed to shared `main`. Undo it without rewriting history.

```bash
git revert <commit-hash>
git push
```

**Why:** the new commit reverses the change while preserving shared history. `git reset --hard` is not the appropriate default for this shared-history scenario.

### Scenario 2: You committed locally but have not pushed; undo the commit and keep changes staged.

```bash
git reset --soft HEAD~1
```

### Scenario 3: You need one fix from another branch, not the whole branch.

```bash
git cherry-pick <commit-hash>
```

### Scenario 4: You accidentally reset and cannot find your previous commit in `git log`.

```bash
git reflog
git switch -c recovery-branch <commit-hash>
```

### Scenario 5: Your feature branch needs the latest `main` and your team prefers linear history.

```bash
git fetch origin
git switch feature/my-feature
git rebase origin/main
```

Do this only when rewriting the feature branch's commits is safe for collaborators.

### Scenario 6: You need remote changes but want to inspect them before integrating.

```bash
git fetch origin
git log --oneline HEAD..origin/main
```

The range shows commits reachable from `origin/main` but not from current `HEAD`.

### Scenario 7: A file has both staged and unstaged changes.

```bash
git diff
git diff --staged
```

The first shows working-tree changes not in the index; the second shows what is staged relative to `HEAD`.

## 13. Quick revision checklist

- Use `git status` first; inspect with `git diff` and `git diff --staged`.
- A commit records staged content, not every edit on disk.
- Use `git restore --staged` to unstage and keep edits.
- Use `git reset --soft` or `--mixed` for appropriate local-commit undo workflows.
- Use `git revert` for a commit already shared with others.
- Use `git stash` to temporarily shelve work; use `-u` to include untracked files.
- Merge combines histories; rebase replays commits and changes replayed hashes.
- Cherry-pick applies one selected commit to the current branch.
- Reflog helps recover local reference movements; create a branch to preserve a recovered commit.
- Preview `git clean` with `-n`; `-fd` deletes untracked files/directories.
- Never force-push shared history casually; coordinate before rewriting commits others depend on.

## 14. Additional high-value commands

### Amend the latest local commit

```bash
git add <forgotten-file>
git commit --amend
```

Use `git commit --amend` to update the latest commit message or replace its snapshot with the current index. It is useful when you forgot a file or want to correct a local commit message.

**Important:** amend creates a replacement commit with a new hash. Avoid amending a commit that has already been pushed and shared unless you have coordinated the history rewrite.

### Interactive rebase: clean up local commits

```bash
git rebase -i HEAD~3
```

Opens an editor for the last three commits. Common actions include:

- `pick` — keep the commit as-is.
- `reword` — keep the changes but edit the message.
- `squash` — combine the commit with the previous picked commit and edit the combined message.
- `fixup` — combine with the previous commit, usually discarding the fixup commit's message.
- `drop` — remove the commit from the rebased sequence.

Use interactive rebase to clean up **local, unpublished** history before opening a PR. It rewrites commit IDs; do not casually rewrite commits other people are using.

### Compare a feature branch with main

```bash
git fetch origin
git diff origin/main...feature/my-feature
git log --oneline origin/main..feature/my-feature
```

- `git diff origin/main...feature/my-feature` compares the feature branch's changes since its merge base with `origin/main`.
- `git log origin/main..feature/my-feature` lists commits reachable from the feature branch but not from `origin/main`.

Use these to review what a PR adds. Confirm that `origin/main` is the intended base branch.

### Rename or remove tracked files

```bash
git mv old-name.txt new-name.txt
git rm obsolete.txt
git status
git commit -m "chore: rename or remove files"
```

Git records snapshots; rename detection is inferred when comparing snapshots. `git mv` and `git rm` update the working tree and index so the operation can be committed. If you delete a file manually, stage the deletion with `git add -A` or `git rm`.

### Ignore generated or local-only files

Create or update a `.gitignore` file, for example:

```gitignore
target/
build/
.env
*.log
```

Patterns prevent matching **untracked** files from being added by ordinary `git add` workflows. If a file is already tracked, adding it to `.gitignore` does not untrack it. To stop tracking a file while keeping it locally:

```bash
git rm --cached .env
git commit -m "chore: stop tracking local environment file"
```

Never commit secrets. If a secret was committed, removing the file in a later commit does not erase it from history; rotate the secret and follow your team's incident procedure.

## 15. Recommended feature-branch workflow

```bash
# Start from an updated base
git switch main
git pull --ff-only origin main
git switch -c feature/my-feature

# Make changes and review the exact snapshot
git status
git diff
git add <files>
git diff --staged
git commit -m "feat: describe change"

# Publish the branch and set its upstream
git push -u origin feature/my-feature
```

Open a pull request on GitHub with `main` as the base and the feature branch as the compare branch. Before requesting review, check the diff, confirm tests pass, and make sure generated files, secrets, and unrelated changes are not included.

## 16. Final command-selection checklist

| Situation | Preferred command |
| --- | --- |
| Discard unstaged edits to a tracked file | `git restore <file>` |
| Unstage but keep edits | `git restore --staged <file>` |
| Undo an unpublished commit but keep staged changes | `git reset --soft HEAD~1` |
| Reverse a commit already shared with the team | `git revert <commit>` |
| Temporarily shelve unfinished work | `git stash` |
| Bring another branch's history into the current branch | `git merge <branch>` |
| Replay a local feature branch on a new base | `git rebase origin/main` |
| Bring one selected commit to the current branch | `git cherry-pick <commit>` |
| Recover a commit after moving/resetting a branch | `git reflog`, then create a recovery branch |
| Correct the latest unpublished commit | `git commit --amend` |
| Preview untracked-file cleanup | `git clean -n` |
| Review changes included by a feature branch | `git diff origin/main...feature/my-feature` |

When unsure: stop, run `git status`, inspect the diff, and identify whether the target is the working tree, index, local history, or shared history before choosing a command.

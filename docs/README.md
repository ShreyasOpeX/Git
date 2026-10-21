# Git and GitHub Notes

A structured, command-focused reference for learning Git fundamentals and preparing for SDE-1 interviews. Follow the guides in order; the fundamentals page explains the basic repository model, while the command guide covers day-to-day workflows and interview scenarios.

## Learning path

### 1. Fundamentals

- [Git fundamentals](git-fundamentals.md) — Git vs GitHub, cloning, working tree and index, staging and commits, branches and `HEAD`, detached HEAD, and a concise introduction to Git's object model.

### 2. Commands, collaboration, and interview revision

- [Git commands and SDE-1 interview guide](git-commands-and-interview-guide.md) — undoing changes, `reset` vs `revert`, stash, merge vs rebase, cherry-pick, reflog recovery, everyday commands, commit cleanup, `.gitignore`, workflows, diagrams, comparison tables, safety notes, and interview scenarios.

## How to use these notes

1. Read a section and run the commands in a disposable practice repository.
2. Run `git status` before and after operations, especially destructive ones.
3. Use the comparison tables to choose a command based on the outcome you need.
4. Practise explaining not just the syntax, but whether a command changes file state, local history, or shared history.

## Safety reminders

- Inspect `git diff` and `git diff --staged` before committing.
- Treat `git reset --hard` and `git clean -fd` as destructive.
- Prefer `git revert` when undoing a commit already shared with collaborators.
- Avoid rewriting shared history with reset, amend, or rebase unless coordinated with the team.
- Never commit secrets; removing them in a later commit does not erase them from history.

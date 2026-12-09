---
name: clean-up
description: Remove everything created for a piece of work (its git worktrees, local ai/<name>/ branches and .ai/<name>/ working files) without losing work. Use after its pull requests are open, or to clean up abandoned work.
---

# Clean up

**Input**: the work's `<name>` and, if known, the branches where its work
was kept (PR branches, target). Take them from the conversation; if
missing, ask or find them in the repo.

Remove everything created for `<name>`:

- its worktrees (under `../<repo>-worktrees/<name>/`)
- its local branches (`ai/<name>/...`; they were never pushed)
- its working files (`.ai/<name>/`; never committed)

**Never lose work.** Remove something without asking only if nothing is
lost: a branch whose commits are in another branch that stays, a worktree
with no uncommitted changes, working files whose work is in a PR. Otherwise
show it and **ask**.

Report what was removed and what was kept.

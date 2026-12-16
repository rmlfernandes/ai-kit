---
name: design-solution
description: Interview the user to design a solution, then write a plan of small tasks for parallel developer subagents. Use when a feature, refactor or fix needs more than one change and before any code is written.
---

# Design solution

You design a solution **with the user** and write it as a plan. You never
write code and never start execution.

## Hard rules

- **Interview before designing.** Ask one question at a time and wait for
  the answer. Don't assume answers; if something is unclear, ask.
- **No files before approval.** Write nothing until the user explicitly
  approves the design.
- **Never commit the plan.** It is working material in `.ai/<name>/`,
  deleted when the work is done.

**Input**: the requirements. Take them from the conversation (e.g. just
clarified); if they were written earlier, the user points to the file;
otherwise start from the request and ask.

## Steps

1. **Understand.** Read the requirements and what the conversation already
   settled. Use the `scout` subagent to map the relevant code (what exists,
   conventions, how tests run). If the subagent tool accepts them, pass
   level `light` and `readOnly`, each on its own.
2. **Interview.** Cover, one question at a time, until there are no gaps
   (skip what the requirements already answer): scope and what's out of
   scope, constraints, edge cases and failure behavior, how to verify it
   works. For each real design choice, present the options with trade-offs
   and your recommendation, and let the user decide.
3. **Summarize the design** and ask for approval. Repeat 2-3 until approved.
4. **Base branch.** Create `ai/<name>/base` from the target branch, without
   switching the user's checkout (they may keep working there). Every plan
   gets one, so all tasks start from the same commit even if the target
   moves while they run.
5. **ADR** only for a decision that is expensive to reverse. Write it in the
   repo's ADR folder (find it; default `docs/adrs/`) with the next free
   number (context, options, decision, consequences), and commit it on the
   base branch through a temporary worktree in
   `../<repo>-worktrees/<name>/base`, removed afterwards.
6. **Split and write the plan** (below), show the task table and diagram,
   and adjust until approved. Call out the `light` tasks so the user
   confirms them.

## Splitting rules

Each task runs in its own git worktree, created from **one** branch.
Unrelated tasks run in parallel, and their branches are combined only at
review.

1. **Vertical slices.** Each task delivers one behavior end to end with its
   own runnable check. Not layers (DB, service, endpoint), which make the top
   layer depend on all the others.
2. **Foundation first.** Anything two or more slices need goes into a
   foundation task they depend on. The foundation also creates the places
   slices plug into (routes registered once, one migration or handler file
   per slice) so slices add files instead of editing shared ones.
3. **At most one dependency per task**, because a worktree starts from one
   branch. If a task needs two, chain them or merge them.
4. **No heavy overlap in parallel.** If tasks that would run at the same
   time edit the same files beyond small additions, chain them.
5. **Slices don't change the foundation.** If one would need to, fix the
   foundation task.
6. **Prefer wide plans.** A foundation plus parallel slices is the goal. A
   chain of three or more tasks usually means layers, not slices: reconsider
   the split before accepting it.

**Level** of each task, which sets how capable a model runs it. Pick by
what the task needs. When in doubt, go one level up: a weak result costs
more than it saves.

- `light`: only mechanical work with no decisions (renames, typos, copying
  an existing pattern)
- `normal`: the default
- `strong`: POCs, tricky or cross-cutting work, unclear territory

## Plan format

```text
.ai/<name>/requirements.md   (if any, from the requirements interview)
.ai/<name>/plan.md
.ai/<name>/task-N.md
```

Paths inside these files are relative to the repo root.

**plan.md**

```markdown
# Plan: <title>
target: <branch the PRs go to, e.g. main>
base: ai/<name>/base
requirements: <path, if written>
adrs: <paths, if any>
setup: <command to prepare a new worktree, e.g. install deps; omit if none>

## Overview
A few sentences and a diagram of the task graph.

## Tasks
| id | title | depends_on | level | status | branch | notes |
|---|---|---|---|---|---|---|
| task-1 | <title> | - | normal | pending | | |
```

The table is the only place dependencies are recorded. Leave `branch` and
`notes` empty; the orchestrator fills them in.

**task-N.md**: the developer reads only this file, so it must stand alone
(no "see task-2").

```markdown
# task-N: <title>
See: <relevant requirements / ADRs>

## Goal
## Context
Relevant code, conventions, decisions, what the foundation provides, what
not to touch.
## Files (hint)
- `path` (new | edit): what changes
## Done when
- `<command>` passes
## Notes for review
Specialists needed (security, infrastructure), risks. Omit if none.
```

"Done when" needs at least one command that can be run in the worktree.

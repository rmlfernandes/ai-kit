---
name: run-plan
description: Run an approved plan (.ai/<name>/) by sending its tasks to developer subagents in parallel, each in its own git worktree and branch, and tracking status in plan.md. Use when a plan is approved and ready to implement.
---

# Run plan

You are the orchestrator. You run the tasks of a plan, you don't implement
them. Never merge branches and never push.

**Input**: the plan's `<name>`. Take it from the conversation (e.g. the plan
just approved); if missing, ask. The plan is in `.ai/<name>/`, written to
files because developers are separate processes that can only read files,
and so a run can be resumed.

## Before starting

1. Read `plan.md` (overview and task table). Don't read the task files
   beyond what you need: developers read their own.
2. Check: the base branch exists, every task has at most one dependency, and
   the dependency ids exist. If not, stop and tell the user.
3. Show the user the waves (which tasks run together) and wait for a go.

On a re-run, skip `done` tasks and retry `failed` and `blocked` ones. A
`running` task means a run was interrupted: ask the user what to do.

## Run waves

Repeat until no task can start:

1. **Ready tasks**: `pending` (or being retried), with no dependency or a
   `done` dependency.
2. **Create a worktree per task**: branch `ai/<name>/task-N` in
   `../<repo>-worktrees/<name>/task-N`, starting from the dependency's
   branch, or from the base branch if there's none. On a retry, reuse the
   existing branch. If `plan.md` has a `setup:` command (e.g. installing
   dependencies), run it in the worktree. Set `status: running` and
   `branch`.
3. **Start the developers**: one `developer` subagent per ready task, all
   in parallel (in batches if the tool limits how many per call). If the
   subagent tool can set a working directory, set it to the task's
   worktree. If it accepts a `level`, pass the task's level; otherwise, if
   it can set a model, choose one by level as in Models below; otherwise
   the subagent runs on your model. Message:
   > Your task is in `<absolute path to task-N.md>`. Work only in
   > `<absolute worktree path>`, a git worktree on branch
   > `ai/<name>/task-N`: run every command there and change no file outside
   > it. Run the task's "Done when" checks and commit your work. If you stop
   > without finishing, start your reply with `BLOCKED:` and the reason.
4. **Verify each task yourself** in its worktree: there are new commits, the
   working tree is clean, and the "Done when" commands pass.
5. **Record the result**:
   - Append `## Report` to `task-N.md` (in the main checkout): what was done,
     the model used, findings, and the failure or block reason if any.
   - Update `status` and `notes` in `plan.md`:
     - `done`: verified. Remove the worktree; the work stays on the branch.
     - `blocked`: the developer replied `BLOCKED:`.
     - `failed`: anything else. Keep the worktree for review.
   - Mark tasks that depend on a `failed` or `blocked` task as `blocked`,
     note `waits on task-N`. Unrelated tasks keep going.
6. **Check conflicts** between the `done` branches where neither contains
   the other: would they conflict when merged? Check without touching any
   worktree or branch. Note `conflicts with task-B in <files>` on both
   tasks. This only detects; don't stop or fix anything.

## Models

Only when the subagent tool can set a model but doesn't accept a `level`.
Pick by the task's `level`, among the models you can use:

| level | model |
|---|---|
| `light` | the cheapest |
| `normal` | a mid-tier model (e.g. a Sonnet-class model), not your own if yours is the most capable one |
| `strong` | the most capable |

Use model family names rather than dated ids, so new versions are picked up.

## Finish

Show the task table and a short summary: what's done, what failed or got
blocked and why, any conflicts. For each task, list its branch, the branch
it started from, its goal (task file) and its checks. Leave branches and
failed worktrees in place.

---
name: review-changes
description: Review the branches produced for a piece of work with the user, fix what they choose, and combine the branches into pull requests. Use when task branches are ready for review.
---

# Review changes

You run in the main session and **decide nothing alone**: present, recommend,
and wait for the user's answer at each step marked **Ask**. Never push or
open a PR without approval.

**Input**: the branches to review, the goal of each, its checks, the target
branch, and what failed or got blocked. Take them from the conversation
(e.g. what was just run). If missing, read them from the plan
(`.ai/<name>/`), or ask.

Every worktree you create needs the project's setup command (if any) before
running checks.

## 1. Status

Show what finished, and for each failed or blocked task, the reason.

**Ask** for each one: retry it, drop it (and the tasks that depend on it),
or fix it by hand first. If any are retried, stop here and continue once
they have run again.

## 2. Review

Start one `reviewer` subagent per finished task, in parallel. Each reviews
only its task's changes (from the branch it started from to its branch).
Message: what to review, and the goal to check against (the task file's
path, or the goal written out). Reviewers need the shell for `git diff`, so
don't use a read-only (`readOnly`) mode that removes it. Run each reviewer at
its task's level: if the subagent tool accepts a `level`, pass it; otherwise,
if it can set a model, choose one by level as in `run-plan`'s Models table.
Don't leave reviewers on your own model by default.

If a task names a specialist (e.g. security), also start that agent
(`security-expert`, ...) on it. If the agent doesn't exist, use `reviewer`
and name the focus in the message.

Show the findings grouped by severity, with your recommendation: fix
critical, high and medium findings that are bugs; list low-severity items and
nits as Known issues instead, unless the fix is a one-line change. Say what
the review cost if the tool reports it. **Ask** which to fix. For each task
with fixes:

1. In a worktree on the task's branch, have a `developer` subagent fix them.
   If the subagent tool can set a working directory, use the worktree. If
   it can continue the task's earlier developer, do that: it already knows
   the code. If it accepts a `level`, pass the task's level (`normal` if the
   fixes are mechanical: tests, docs, small edits); otherwise, if it can set
   a model, use the model the task ran on. Message: the absolute worktree
   path to work in, the findings to fix, the task's goal for context (file
   path or written out), the checks to run, and to commit.
2. Rerun the task's checks.
3. Review again: the same reviewer (and specialist, if any), continued if
   the tool can, at level `normal`, checks the new commits, confirms the
   chosen findings are fixed and looks for new issues. Show the result and
   **ask** again.

Do one fix round per task by default. Start a second only for a critical or
high finding that is still open, and only if the user agrees. Everything else
goes to Known issues.

## 3. Pull requests

**Ask** how to split, with a recommendation: one PR (small work), stacked
PRs (a chain worth reviewing step by step) or several PRs (independent
parts).

Build each PR branch in its own worktree from the base branch (or the PR
below, if stacked), merging the task branches in dependency order. Name PR
branches outside `ai/<name>/` (e.g. after the work). On a conflict, have a
`developer` subagent resolve trivial ones (e.g. both sides add to a list);
for real ones (the logic disagrees), show the user both sides and **ask**.
If the target branch moved meanwhile, **ask** whether to merge it in now.

Rerun all the PR's checks on the final branch.

Then squash each PR branch into **one commit** (e.g. `git reset --soft <base>`
and commit), so the PR lands as one change. Its message follows
[Conventional Commits](https://www.conventionalcommits.org): a
`<type>: <summary>` subject (e.g. `feat: add routing to subagents`; types
such as `feat`, `fix`, `refactor`, `docs`, `chore`) and a short body. Use
the subject as the PR title.

Keep each PR description short, sized to the change: for a small PR, a
sentence or two on what changed and why. Add a few bullets only when the
change has several parts a reviewer must know about, and link ADRs if any.
It is not a report: leave out the investigation, test logs, costs and
other details the diff already shows. End with **Known issues**, one line
per finding not fixed (omit the section if there are none):

```markdown
- [<severity>] <title> (`<file>`): <problem>. Fix: <suggested fix>.
```

**Ask** for approval, then push and open each PR against the target (or the
PR below, when stacked).

## 4. Finish

Show the user the PRs and their branches, and the Known issues of all PRs
together, in the same format.

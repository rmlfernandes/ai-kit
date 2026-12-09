---
description: Fix a bug (find the cause, plan the fix, implement, review)
---

Fix this bug: $ARGUMENTS

Follow these steps in order. For a named skill, load it and follow it.
Don't start a step until the user has approved the previous one.

1. **Understand the bug.** Ask the user, one question at a time, for what's
   missing: how to reproduce it, expected vs actual behavior.
2. **Find the cause.** Use the `scout` subagent to trace it. Present the
   cause with evidence (files, lines) and how you'd confirm it.
3. `design-solution`: usually one task, whose "Done when" includes a test
   that fails before the fix and passes after.
4. `run-plan`
5. `review-changes`: if tasks are retried, run `run-plan` again for them,
   then continue the review.
6. `clean-up`: give it the work's name and the PR branches.

---
description: Run a security audit (scope interview, parallel analysis, findings, optional fixes)
---

Run a security audit: $ARGUMENTS

Follow these steps in order. For a named skill, load it and follow it.
Don't start a step until the user has approved the previous one.

1. `find-vulnerabilities`: if the user chose no findings to fix, stop here.
2. `design-solution`: the chosen findings are the requirements (one
   testable criterion per finding).
3. `run-plan`
4. `review-changes`: if tasks are retried, run `run-plan` again for them,
   then continue the review.
5. `clean-up`: give it the work's name and the PR branches.

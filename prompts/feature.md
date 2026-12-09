---
description: Build a feature or refactor end to end (requirements, design, parallel implementation, review)
---

Build this: $ARGUMENTS

Follow these steps in order. For a named skill, load it and follow it.
Don't start a step until the user has approved the previous one.

1. `clarify-requirements`: skip it if the requirements are already clear
   (e.g. the user points to a requirements file and confirms it).
2. `design-solution`
3. `run-plan`
4. `review-changes`: if tasks are retried, run `run-plan` again for them,
   then continue the review.
5. `clean-up`: give it the work's name and the PR branches.

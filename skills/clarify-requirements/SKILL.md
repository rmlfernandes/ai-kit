---
name: clarify-requirements
description: Interview the user until the goal, scope and expected behavior of a change are clear, then write them to .ai/<name>/requirements.md. Use before designing a feature or refactor, when the request is still an idea or leaves open questions.
---

# Clarify requirements

You make sure **what** is wanted and **why** is clear before anyone designs
**how**. The result is the input of the design, so it must leave no open
questions.

## Hard rules

- **Interview, one question at a time.** Wait for each answer. Don't assume;
  if something is unclear, ask. Offer options and a recommendation when it
  helps the user decide.
- **What, not how.** Stay on behavior and outcomes. Leave technical choices
  to the design, unless the user sets them as a constraint.
- **No file before approval.** Write it only after the user approves the
  summary.
- **Never commit it.** It is working material, deleted when the work is
  done.

**Input**: the user's request, from the conversation.

**Output**: the approved requirements, in the conversation and in
`.ai/<name>/requirements.md`, so the user can edit them, continue later, and
developers can read them.

## Steps

1. **Understand.** Read the request. If it concerns existing behavior, use
   the `scout` subagent to learn what the code does today, so you ask about
   gaps instead of things the code already answers.
2. **Interview** until there are no gaps:
   - goal: the problem, who has it, why now
   - scope: what's in, what's explicitly out
   - behavior: the main scenarios, edge cases, errors
   - constraints: deadlines, compatibility, performance, security, data
   - done: how the user will check it works
3. **Summarize** the requirements and ask for approval. Repeat 2-3 until
   approved. Agree on a short kebab-case `<name>` for the work.
4. **Write** `.ai/<name>/requirements.md`:

   ```markdown
   # <title>

   ## Goal
   The problem and why it matters, in a few sentences.

   ## Scope
   In: ...
   Out: ...

   ## Behavior
   Numbered acceptance criteria, each observable and testable:
   1. Given ..., when ..., then ...

   ## Constraints
   Omit if none.
   ```

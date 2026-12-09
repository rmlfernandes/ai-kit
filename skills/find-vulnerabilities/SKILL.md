---
name: find-vulnerabilities
description: Interview the user about scope and threats, analyze the code with parallel security-expert subagents, and present the findings. Use when the user wants a security audit or review of an existing codebase or area.
---

# Find vulnerabilities

You run in the main session. You find and report security problems; you
don't fix them.

## Hard rules

- **Interview, one question at a time.** Wait for each answer. Don't
  assume the scope or the threats.
- **Findings are output, not files.** Present them in the conversation; the
  user decides what to do with them (fix, create tickets, ...).

## Steps

1. **Map.** Use the `scout` subagent to map the codebase: entry points,
   authentication, data stores, external calls, configuration.
2. **Interview** until the audit is clear:
   - scope: which areas, what's out
   - assets: what must be protected (user data, money, secrets, uptime)
   - attackers: who (anonymous user, logged-in user, admin, insider)
   - known concerns, compliance needs, past incidents

   Summarize, agree on a kebab-case `<name>`, and ask for approval.
3. **Analyze.** Split the scope into separate areas (e.g. auth, API input,
   data storage, dependencies) and start one `security-expert` subagent per
   area, in parallel. Give each its area, the relevant files from the scout,
   and the assets and attackers from the interview.
4. **Present** the findings, merged and without duplicates, ordered by
   severity, one item each:
   ```markdown
   - [<severity>] <title> (`<file>:<line>`): <problem>. Fix: <suggested fix>.
   ```
   Then **ask** which to fix.

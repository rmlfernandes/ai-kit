# ai-kit

Skills, agents and prompts I use with AI coding agents.

## Skills

- `clarify-requirements`: interview the user until the goal and scope of a change are clear
- `design-solution`: design a solution with the user and split it into small tasks
- `run-plan`: run a plan's tasks in parallel, each in its own git worktree
- `review-changes`: review the task branches, fix what the user chooses and open pull requests
- `clean-up`: remove the worktrees, branches and working files of a piece of work
- `find-vulnerabilities`: find security problems in a codebase and report them

## Agents

- `scout`: explores the code and returns what other agents need
- `developer`: implements one task
- `reviewer`: reviews changes against a goal, read-only
- `security-expert`: reviews code for vulnerabilities, read-only

## Prompts

- `feature`: build a feature or refactor, from requirements to pull requests
- `bugfix`: fix a bug, from finding the cause to pull requests
- `security-audit`: run a security audit and optionally fix the findings

The workflow is inspired by [Matt Pocock's skills](https://github.com/mattpocock/skills).
`scout` and `reviewer` are adapted from [pi](https://github.com/earendil-works/pi); see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Feel free to copy anything.

---
description: Generate conventional commit message from git changes
model: openrouter/mistralai/devstral-2512:free
---

Analyze the current git repository changes and generate an appropriate conventional commit message.

First, check if this is a git repository by running: !`git status`

If it's not a git repository, tell the user: "This command only works in a git repository."

If it is a git repository:

1. Review the current changes: !`git diff`

2. Based on the diff, generate a conventional commit message

The commit message format is:
<type>[optional scope]: <description>

Common commit types:

- feat: A new feature
- fix: A bug fix
- docs: Documentation only changes
- style: Code style changes (formatting, white-space, etc.)
- refactor: Code refactoring without changing behavior
- perf: Performance improvements
- test: Adding or updating tests
- build: Changes to build system or dependencies
- ci: CI/CD configuration changes
- chore: Maintenance tasks, updates, etc.
- revert: Revert a previous commit

Guidelines:

- Keep description short and imperative (e.g., "add button component", not "adds button component")
- Use lowercase for type and description
- If the change is breaking, add ! after type/scope, e.g., "feat!: breaking API change"
- Optionally add a scope in parentheses, e.g., "feat(auth): add login function"

After generating the commit message, run the git command using the Bash tool to commit the changes.

---
id: a-dbc3
status: open
deps: []
links: []
created: 2026-02-14T00:28:52Z
type: task
priority: 3
assignee: Steve Macbeth
---
# Update CLAUDE.md: Beads uses .git/info/exclude for local ignores, not .gitignore

Beads stores local ignores in .git/info/exclude rather than .gitignore, causing gitignore inheritance issues in worktrees. This is a critical architectural detail for projects using Beads that affects how ignore rules propagate across branches.


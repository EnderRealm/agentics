---
id: a-dc33
status: open
deps: []
links: []
created: 2026-02-14T00:28:52Z
type: task
priority: 3
assignee: Steve Macbeth
---
# Update CLAUDE.md: Ticket (tk) stores issues as markdown files with no daemon or database

Ticket CLI uses a much simpler architecture than Beads—issues stored as markdown in .tickets/ directory with no daemon or database requirement. This eliminates race conditions and complexity, making it suitable for lightweight project scaffolding.


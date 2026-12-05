---
id: a-33ae
status: open
deps: []
links: []
created: 2026-02-14T00:28:52Z
type: task
priority: 3
assignee: Steve Macbeth
---
# Update CLAUDE.md: bd commands auto-spawn daemon if one isn't running

The Beads CLI automatically spawns a daemon when invoked if one doesn't exist, making it difficult to control daemon lifecycle. This explains persistent race conditions and prevents fine-grained control over daemon startup flags and isolation.


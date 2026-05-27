# RI (理)

**CLI + MCP server** for semantic architecture extraction, validation, and visualization.  
`github.com/sazardev/ri` · Go 1.25.1 · single binary · greenfield project (no source code yet).

## Planned layout (see SPEC.md)

```
cmd/ri/          — CLI entrypoint
cmd/ri-mcp/      — MCP server entrypoint
internal/ast/    — tree-sitter wrappers (grammar loading per language)
internal/domain/ — core entities: nodes, graphs, dependencies, rules
internal/rules/  — dependency validation (Hexagonal/Clean Architecture)
internal/mcp/    — stdio MCP server + tool definitions
internal/tui/    — Bubbletea models, ASCII/Mermaid rendering
pkg/diagram/     — exportable graph formatter (reusable by third parties)
```

## Stack

| Concern | Library |
|---------|---------|
| AST parsing | `go-tree-sitter` (dynamic grammars) |
| TUI | `charmbracelet/bubbletea` + `charmbracelet/lipgloss` |
| Graph | `gonum/graph` or lightweight custom |
| MCP | Native stdio protocol implementation |

## Installed OpenCode skills

- `caveman`, `caveman-commit`, `caveman-review`
- `golang-patterns`, `golang-testing`

## Conventions

- **Architecture-first**: every implementation must respect the hexagonal / Clean Architecture rules in `SPEC.md`
- **Dual output path**: all features produce both CLI (human) and MCP (agent) output — never one without the other
- **Context minimization**: the core value prop is sending only contracts (interfaces/ports) to the LLM, never internal logic
- `.gitignore` ignores `.env` and `*.exe`

## Commands

No build/test/lint infrastructure exists yet (no Makefile, no CI). This file must be updated once commands are established.

## Source of truth

`SPEC.md` — read it before implementing or modifying features.

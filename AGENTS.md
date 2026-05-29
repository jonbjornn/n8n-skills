# AGENTS.md

This file provides guidance to Agent Skills clients when working with this repository.

## Project Overview

This is the **n8n-skills** repository: 7 complementary Agent Skills that teach AI assistants how to build production-ready n8n workflows using the n8n-mcp MCP server.

## Repository Structure

```
n8n-skills/
├── README.md
├── LICENSE
├── AGENTS.md
├── CLAUDE.md              # Claude Code-specific project instructions
├── skills/                # Individual skill implementations
├── evaluations/           # Test scenarios for each skill
├── docs/                  # Documentation
├── dist/                  # Distribution packages
└── .claude-plugin/        # Claude Code plugin metadata
```

## Skill Model

- `skills/*/SKILL.md` files are runtime-neutral Agent Skills.
- Reference markdown files live beside each `SKILL.md` and should be loaded only when relevant.
- `.claude-plugin/` is packaging metadata for Claude Code and should be preserved for compatibility.
- OpenClaw, Codex, Pi, and similar clients should install the individual folders under `skills/`.

## Safety

n8n-mcp can expose tools that modify live n8n instances. Treat workflow creation, updates, activation, test execution, credential changes, data table writes, and deletion as production operations unless the user has confirmed the target is a sandbox.

Prefer read-only inspection and validation before writes:

1. Inspect with `search_nodes`, `get_node`, `n8n_list_workflows`, and `n8n_get_workflow`.
2. Validate with `validate_node`, `validate_workflow`, or `n8n_validate_workflow`.
3. Use `validateOnly` or `dryRun` when available.
4. Ask for explicit confirmation before destructive or externally visible operations.

## Development Notes

- Keep `SKILL.md` concise and put detailed examples in reference files.
- Preserve valid YAML frontmatter with `name` and `description`.
- Avoid client-specific assumptions in skill bodies.
- Keep Claude Code packaging docs as compatibility notes, not as the only supported path.

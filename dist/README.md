# n8n-mcp Skills - Distribution Packages

This folder contains distribution packages for Agent Skills clients.

## Available Packages

### Individual Skill Zips

Upload each skill separately in assistants that support skill zip upload:

- `n8n-expression-syntax-v1.9.0.zip` - n8n expression syntax and common patterns
- `n8n-mcp-tools-expert-v1.9.0.zip` - Expert guide for using n8n-mcp tools
- `n8n-workflow-patterns-v1.9.0.zip` - 6 proven workflow architectural patterns
- `n8n-validation-expert-v1.9.0.zip` - Validation error interpretation and fixing
- `n8n-node-configuration-v1.9.0.zip` - Operation-aware node configuration
- `n8n-code-javascript-v1.9.0.zip` - JavaScript in n8n Code nodes
- `n8n-code-python-v1.9.0.zip` - Python in n8n Code nodes

### Complete Plugin Bundle

- `n8n-mcp-skills-v1.9.0.zip` - All 7 skills plus Claude Code plugin metadata

The bundle is useful for Claude Code plugin installation. Other Agent Skills clients can usually install from the repository `skills/` directory directly.

## Which Package Should I Use?

- **OpenClaw** - Copy `skills/*` into `~/.openclaw/workspace/skills/`
- **Codex** - Copy `skills/*` into `~/.codex/skills/`
- **Pi** - Copy `skills/*` into `~/.pi/agent/skills/`
- **Claude Code** - Use the complete plugin bundle or copy individual skills into `~/.claude/skills/`
- **Claude.ai / web assistants** - Upload individual zips separately
- **API / SDK** - Extract the `skills/` folder and load the `SKILL.md` files programmatically

## What's Included in Each Package

### Individual Skill Packages

Each zip contains a skill folder at the root:

```
<skill-name>/
├── SKILL.md
├── README.md
└── [Reference files]
```

### Complete Plugin Bundle

```
.claude-plugin/
  ├── plugin.json
  └── marketplace.json
README.md
LICENSE
skills/
  ├── n8n-expression-syntax/
  ├── n8n-mcp-tools-expert/
  ├── n8n-workflow-patterns/
  ├── n8n-validation-expert/
  ├── n8n-node-configuration/
  ├── n8n-code-javascript/
  └── n8n-code-python/
```

## Verification

After installation, test skills by asking:

```
"How do I write n8n expressions?"
  -> Should activate: n8n Expression Syntax

"Find me a Slack node"
  -> Should activate: n8n MCP Tools Expert

"Build a webhook workflow"
  -> Should activate: n8n Workflow Patterns

"How do I access webhook data in a Code node?"
  -> Should activate: n8n Code JavaScript

"Can I use pandas in Python Code node?"
  -> Should activate: n8n Code Python
```

## Requirements

- n8n-mcp MCP server installed and configured
- An AI assistant or SDK that can load Agent Skills or equivalent `SKILL.md` folders
- MCP configured with n8n-mcp server when using MCP-backed tools

## Documentation

For detailed installation instructions, see:

- Main README: `../README.md`
- Installation Guide: `../docs/INSTALLATION.md`
- Usage Guide: `../docs/USAGE.md`

## Troubleshooting

**Zip upload error: "Zip must contain exactly one SKILL.md file"**
- Use the individual skill zips, not the complete plugin bundle
- Each skill must be uploaded separately

**Skills not activating**
- Verify skills are in your client's skill directory
- Check that n8n-mcp MCP server is running
- Reload or restart your agent client

**Skills not triggering**
- Skills activate based on keywords in your queries
- Try more specific questions matching skill descriptions
- Check that `SKILL.md` files have valid YAML frontmatter

## License

MIT License - see `../LICENSE` file

## Credits

Conceived by Romuald Czlonkowski - https://www.aiadvisors.pl/en

Part of the [n8n-mcp project](https://github.com/czlonkowski/n8n-mcp).

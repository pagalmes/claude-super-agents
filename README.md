# Claude Agents Collection

A personal collection of custom Claude Code agents/subagents for specialized tasks.

## Structure

```
claude-agents/
├── agents/                    # Agent definitions (.md files)
│   └── excalidraw-presentation.md
├── skills/                    # Skill definitions (future)
├── templates/                 # Reusable templates
└── README.md
```

## Installation

### Project-level (single project)
```bash
cp agents/*.md /path/to/your/project/.claude/agents/
```

### User-level (all projects)
```bash
cp agents/*.md ~/.claude/agents/
```

## Available Agents

| Agent | Description |
|-------|-------------|
| `excalidraw-presentation` | Generates Excalidraw presentations from markdown outlines |

## Usage

Agents are automatically invoked by Claude when relevant, or you can manage them with `/agents`.

## Creating New Agents

Use this template:

```markdown
---
name: agent-name
description: Clear description of what this agent does
tools: Read, Write, Glob, Grep
model: sonnet
---

# Agent Name

[System prompt instructions here]
```

## Resources

- [Claude Code Subagents Docs](https://code.claude.com/docs/en/sub-agents)
- [Agent Skills Spec](https://agentskills.io)

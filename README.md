# OpenCode Configuration Template

A comprehensive OpenCode configuration template with custom agents, commands, skills, and superpowers.

## What's Included

| Folder | Description |
|--------|-------------|
| `agent/` | Custom AI agents (backend, frontend, database, code-review, etc.) |
| `command/` | Slash commands (`/commit`, `/fix`, `/optimize`, `/debug`, etc.) |
| `context/` | Contextual knowledge for different domains |
| `skill/` | Reusable skill definitions |
| `skills/` | Additional skill implementations |
| `superpowers/` | 40+ specialized superpowers (code-review, brainstorming, TDD, etc.) |
| `AGENTS.md` | Global agent rules and guidelines |

## Quick Start

### 1. Clone this repo to your OpenCode config folder

**Windows:**
```bash
git clone https://github.com/Yeyodra/Opencode-template.git C:\Users\<USERNAME>\.config\opencode
```

**macOS/Linux:**
```bash
git clone https://github.com/Yeyodra/Opencode-template.git ~/.config/opencode
```

### 2. Create your `opencode.json`

Create `opencode.json` in the config folder with your providers and MCP servers:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "pandoc": {
      "type": "local",
      "command": ["python", "-m", "uv", "tool", "run", "mcp-pandoc"],
      "enabled": true
    },
    "pdf-reader": {
      "type": "local",
      "command": ["npx", "-y", "@sylphx/pdf-reader-mcp"],
      "enabled": true
    },
    "exa": {
      "type": "remote",
      "url": "https://mcp.exa.ai/mcp",
      "enabled": true
    },
    "figma": {
      "type": "remote",
      "url": "https://mcp.figma.com/mcp",
      "enabled": true
    }
  },
  "provider": {
    "anthropic": {
      "npm": "@ai-sdk/anthropic",
      "options": {
        "apiKey": "YOUR_API_KEY"
      }
    }
  }
}
```

### 3. Customize `AGENTS.md`

Edit `AGENTS.md` to match your preferences and workflow.

## Agents Overview

### Core Agents
- `frontend-developer` - React, Next.js, Tailwind CSS
- `backend-specialist` - API design, Node.js, TypeScript
- `database-architect` - Schema design, optimization
- `code-reviewer` - Code quality and security review

### Specialized Agents
- `typescript-pro` - Advanced TypeScript patterns
- `database-optimizer` - Query optimization
- `frontend-security-coder` - XSS prevention, client-side security
- `backend-security-coder` - Auth, API security

## Superpowers (40+)

Located in `superpowers/`:

- `brainstorming` - Creative exploration before implementation
- `code-review` - Automated PR review
- `test-driven-development` - TDD workflow
- `frontend-design` - UI/UX best practices
- `backend-dev` - Backend development workflow
- `database-design` - Schema modeling
- `systematic-debugging` - Bug investigation
- And many more...

## Commands

Located in `command/`:

| Command | Description |
|---------|-------------|
| `/commit` | Smart git commit with conventional messages |
| `/fix` | Debug and fix issues |
| `/optimize` | Performance optimization |
| `/review` | Code review |
| `/debug` | Systematic debugging |
| `/enhance` | Feature enhancement |

## Contributing

Feel free to fork and customize for your own workflow!

## License

MIT

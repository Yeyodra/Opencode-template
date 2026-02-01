# OpenCode Configuration Template

A comprehensive OpenCode configuration template with custom agents, commands, skills, and superpowers.

## What's Included

| Folder | Description |
|--------|-------------|
| `agent/` | Custom AI agents (penelitian-ilmiah, game-developer, etc.) |
| `agents/` | Additional agent definitions |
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

Copy `opencode.example.json` to `opencode.json` and fill in your credentials:

```bash
cp opencode.example.json opencode.json
```

Then edit `opencode.json` with your API keys and endpoints.

### 3. Install Required Tools

See [Required Tools](#required-tools) section below.

### 4. Customize `AGENTS.md`

Edit `AGENTS.md` to match your preferences and workflow.

---

## Required Tools

### Global Dependencies

| Tool | Install Command | Required For |
|------|-----------------|--------------|
| **Node.js 18+** | [nodejs.org](https://nodejs.org) | All MCP servers |
| **Python 3.10+** | [python.org](https://python.org) | Pandoc MCP, OpenDraft |
| **uv** | `pip install uv` | Python package management |
| **Java 11+** | [adoptium.net](https://adoptium.net) | PlantUML diagrams |

### MCP Server Dependencies

| MCP | Install | Description |
|-----|---------|-------------|
| **pandoc** | `pip install uv` then auto-installs | Document conversion (MD → DOCX/PDF) |
| **pdf-reader** | Auto via `npx` | Read PDF files |
| **exa** | Remote (no install) | Web search |
| **figma** | Remote (no install) | Figma integration |
| **context7** | Auto via `npx` + API key | Library documentation |
| **blender** | `pip install blender-mcp` + Blender addon | Blender 3D control |
| **unityMCP** | Unity package | Unity integration |

---

## Agent-Specific Requirements

### `penelitian-ilmiah` (Indonesian Scientific Writing)

Agent untuk membantu penulisan Penelitian Ilmiah/Skripsi/Tugas Akhir sesuai format Universitas Gunadarma.

**Required Tools:**

| Tool | Install | Purpose |
|------|---------|---------|
| **TeXstudio** | [texstudio.org](https://texstudio.org) | LaTeX editor |
| **MiKTeX** atau **TeX Live** | [miktex.org](https://miktex.org) | LaTeX compiler |
| **Mermaid CLI** | `npm install -g @mermaid-js/mermaid-cli` | Generate ERD, flowchart |
| **PlantUML** | Download [plantuml.jar](https://plantuml.com/download) | Generate UML diagrams |
| **Java 11+** | Required for PlantUML | Run PlantUML |

**Diagram Generation Commands:**
```bash
# Mermaid (ERD, Flowchart)
mmdc -i diagram.mmd -o diagram.png -b white -w 1200

# PlantUML (Use Case, Activity, Sequence, Class)
java -jar plantuml.jar -tpng diagram.puml
```

**Features:**
- Generate draft BAB 1-4 sesuai pedoman Gunadarma 2025
- Standalone LaTeX files (bisa compile sendiri untuk preview)
- Dynamic diagram generation dari kode project
- Citation management dengan OpenDraft
- Progress tracking via `progress.json`

---

### `game-developer` (Game Development)

Agent untuk game development dengan Unity atau Godot.

**Required Tools:**

| Tool | Install | Purpose |
|------|---------|---------|
| **Unity 2022+** | [unity.com](https://unity.com) | Game engine |
| **Unity MCP Package** | Via Package Manager | AI integration |
| **Blender 3.6+** | [blender.org](https://blender.org) | 3D modeling |
| **Blender MCP Addon** | `pip install blender-mcp` | AI control for Blender |

---

## Agents Overview

### Custom Agents (in `agent/`)

| Agent | Description |
|-------|-------------|
| `penelitian-ilmiah` | Indonesian scientific writing (PI/Skripsi) for Gunadarma |
| `game-developer` | Unity/Godot game development |

### Core Agents (in `agents/`)

| Agent | Description |
|-------|-------------|
| `frontend-developer` | React, Next.js, Tailwind CSS |
| `backend-specialist` | API design, Node.js, TypeScript |
| `database-architect` | Schema design, optimization |
| `code-reviewer` | Code quality and security review |

### Specialized Agents

| Agent | Description |
|-------|-------------|
| `typescript-pro` | Advanced TypeScript patterns |
| `database-optimizer` | Query optimization |
| `frontend-security-coder` | XSS prevention, client-side security |
| `backend-security-coder` | Auth, API security |

---

## MCP Servers

### Configured in `opencode.example.json`

| MCP | Type | Description |
|-----|------|-------------|
| `pandoc` | Local | Convert documents (MD, DOCX, PDF, LaTeX) |
| `pdf-reader` | Local | Read and extract PDF content |
| `exa` | Remote | Web search via Exa AI |
| `figma` | Remote | Figma design integration |
| `context7` | Local | Library docs (requires API key) |
| `blender` | Local | Control Blender 3D via AI |
| `unityMCP` | Remote | Unity game engine integration |

### Getting API Keys

| Service | Get Key At |
|---------|-----------|
| Context7 | [upstash.com](https://upstash.com) |
| Exa | [exa.ai](https://exa.ai) (free tier available) |
| Figma | [figma.com/developers](https://figma.com/developers) |

---

## Superpowers (40+)

Located in `superpowers/`:

| Superpower | Description |
|------------|-------------|
| `brainstorming` | Creative exploration before implementation |
| `code-review` | Automated PR review |
| `test-driven-development` | TDD workflow |
| `frontend-design` | UI/UX best practices |
| `backend-dev` | Backend development workflow |
| `database-design` | Schema modeling |
| `systematic-debugging` | Bug investigation |
| `ui-ux-pro-max` | Advanced UI/UX patterns |
| `changelog-generator` | Auto changelog from commits |
| And many more... | |

---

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

---

## File Structure

```
~/.config/opencode/
├── opencode.json          # Your config (gitignored, has credentials)
├── opencode.example.json  # Template config (safe to commit)
├── AGENTS.md              # Global agent rules
├── agent/                 # Custom agents
│   ├── penelitian-ilmiah.md
│   └── game-developer.md
├── agents/                # More agent definitions
├── command/               # Slash commands
├── context/               # Domain knowledge
├── skill/                 # Skill definitions
├── skills/                # Skill implementations
├── superpowers/           # 40+ superpowers
└── plugin/                # Plugins
```

---

## Contributing

Feel free to fork and customize for your own workflow!

## License

MIT

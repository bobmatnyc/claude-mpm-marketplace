# claude-mpm Plugin Marketplace

Plugin marketplace for **Claude MPM** (Multi-Agent Project Manager) -- a Claude Code
plugin that provides agent orchestration, delegation tracking, cross-project messaging,
and session monitoring.

## Available Plugins

| Plugin | Description |
|--------|-------------|
| **claude-mpm** | Multi-Agent Project Manager -- orchestrate Claude with specialized agents for research, engineering, QA, ops, and more |

## Installation

### Step 1: Add the Marketplace

```bash
claude plugin marketplace add bobmatnyc/claude-mpm-marketplace
```

### Step 2: Install the Plugin

```bash
claude plugin install claude-mpm@claude-mpm-marketplace
```

### Step 3: Install the Python Package (recommended)

The plugin provides hooks, skills, slash commands, and MCP server configuration.
For full functionality, install the `claude-mpm` Python package:

```bash
# Recommended
uv tool install claude-mpm

# Or via pip
pip install claude-mpm

# Or via pipx
pipx install claude-mpm
```

The plugin degrades gracefully without the package installed -- hooks return
`{"continue": true}` and slash commands report that MPM is not available.

## What the Plugin Provides

| Component | Description |
|-----------|-------------|
| **Hooks** | Agent delegation tracking, session monitoring, and event handling (PreToolUse, PostToolUse, Stop, UserPromptSubmit, SubagentStop) |
| **Skills** | MPM orchestrator skill -- delegation-first agent management, available agent types, verification protocol |
| **Commands** | `/mpm-status` and `/mpm-help` slash commands for quick system status and reference |
| **MCP Servers** | `mpm-messaging` -- cross-project messaging between Claude instances |

## Agent Types

The MPM orchestrator supports delegation to specialized agents:

| Agent | Specialization |
|-------|---------------|
| **engineer** | Code implementation, refactoring, architecture |
| **research** | Investigation, analysis, information gathering |
| **qa** | Testing, quality assurance, verification |
| **ops** | Deployment, infrastructure, CI/CD |
| **security** | Security audits, vulnerability assessment |
| **docs** | Documentation, technical writing |
| **data** | Data analysis, ETL, database operations |
| **design** | UI/UX design, prototyping |

## Links

- **Main Repository**: [github.com/bobmatnyc/claude-mpm](https://github.com/bobmatnyc/claude-mpm)
- **PyPI**: [pypi.org/project/claude-mpm](https://pypi.org/project/claude-mpm/)
- **Documentation**: [github.com/bobmatnyc/claude-mpm/wiki](https://github.com/bobmatnyc/claude-mpm/wiki)

## License

MIT -- see [plugins/claude-mpm/LICENSE](./plugins/claude-mpm/LICENSE).

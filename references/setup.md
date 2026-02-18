# Serena MCP Setup Guide

## Prerequisites

Install `uv` (Python package manager) if not already installed:
```bash
# On Windows (PowerShell)
irm https://astral.sh/uv/install.ps1 | iex

# On macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Installation

The easiest way to run Serena is via uvx from GitHub:

```bash
uvx --from git+https://github.com/oraios/serena serena start-mcp-server --help
```

## Claude Code Setup

Add to your Claude Code MCP configuration (usually in `~/.claude/mcp_config.json` or similar):

```json
{
  "mcpServers": {
    "serena": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/oraios/serena",
        "serena",
        "start-mcp-server"
      ]
    }
  }
}
```

## Claude Desktop Setup

Add to your Claude Desktop MCP config:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "serena": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/oraios/serena",
        "serena",
        "start-mcp-server"
      ]
    }
  }
}
```

## Command Line Options

```bash
# Start with specific project directory
uvx --from git+https://github.com/oraios/serena serena start-mcp-server --project-path /path/to/project

# Start with specific language
uvx --from git+https://github.com/oraios/serena serena start-mcp-server --language python

# Show all options
uvx --from git+https://github.com/oraios/serena serena start-mcp-server --help
```

## Verification

After setup, restart Claude Code/Desktop. You should see Serena tools available:
- `find_symbol`
- `list_symbols`
- `find_referencing_symbols`
- `insert_after_symbol`
- `replace_symbol`
- `rename_symbol`
- And more...

## Troubleshooting

**Issue**: Serena tools not appearing
- **Solution**: Ensure MCP config is valid JSON and restart the client

**Issue**: Language server not starting
- **Solution**: Check that the required language server is installed for your project's language

**Issue**: "uvx command not found"
- **Solution**: Install uv from https://astral.sh/uv/

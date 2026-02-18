# Serena Technical Details

## Architecture

Serena operates on two backend technologies:

### 1. Language Server Protocol (LSP)

Serena uses `solidlsp`, a custom LSP abstraction layer built on top of `multilspy`. This provides:
- Pure synchronous LSP calls
- Symbol-level code understanding
- Cross-file reference tracking
- Hierarchical symbol relationships

**Supported LSP features:**
- Symbol discovery and navigation
- Reference finding
- Symbol renaming
- Code completion (via LSP)
- Diagnostics and error checking

### 2. Serena JetBrains Plugin

The JetBrains plugin leverages the IDE's powerful code analysis engine:
- Full IDE-level code understanding
- Refactoring capabilities
- Index-based fast lookup
- All JetBrains-supported languages

## Tool Implementation

All Serena tools inherit from `serena.agent.Tool` and implement the `apply` method:

```python
from serena.agent import Tool

class CustomTool(Tool):
    def apply(self, params):
        # Tool implementation
        return result
```

## MCP Integration

Serena's MCP server exposes tools via the Model Context Protocol:
- Each tool is registered as an MCP tool
- Parameters are validated and type-checked
- Results are returned in structured format

### Available MCP Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `find_symbol` | Locate a symbol by name | `symbol_name`, `symbol_type` (optional) |
| `list_symbols` | List symbols in scope | `file_path` or `directory_path` |
| `find_referencing_symbols` | Find all references | `symbol_name`, `file_path` |
| `find_symbols_with_hierarchy` | Discover with hierarchy | `parent_symbol` (optional) |
| `insert_after_symbol` | Insert code after symbol | `symbol_name`, `code_to_insert` |
| `replace_symbol` | Replace symbol definition | `symbol_name`, `new_definition` |
| `rename_symbol` | Rename symbol | `old_name`, `new_name` |
| `delete_symbol` | Delete symbol | `symbol_name` |
| `get_symbol_location` | Get file and line | `symbol_name` |
| `get_symbol_context` | Get surrounding code | `symbol_name`, `context_lines` |

## Performance Characteristics

### Token Efficiency

Serena significantly reduces token usage by:
- Reading only symbol definitions, not entire files
- Precise location targeting (line numbers)
- Structured symbol data vs raw text

**Typical savings:**
- Small edits: 50-70% fewer tokens
- Large codebases: 80-90% fewer tokens
- Reference finding: 90%+ fewer tokens

### Latency

- Symbol lookup: 10-100ms (cached) to 500ms (cold)
- Reference finding: 100-500ms depending on project size
- Edit operations: 50-200ms

## Extending Serena

### Adding a New Tool

```python
from serena.agent import Tool, SerenaAgent

class MyCustomTool(Tool):
    name = "my_custom_tool"
    description = "Does something custom"

    def apply(self, params):
        # Implementation
        return {"result": "value"}

# Register with agent
agent = SerenaAgent()
agent.register_tool(MyCustomTool())
```

### Adding Language Support

New languages can be added by:
1. Identifying the appropriate LSP server
2. Adding configuration to `solidlsp/language_servers.yaml`
3. Testing symbol discovery and editing

## Limitations

- **Rider (JetBrains)**: Not supported by Serena JetBrains plugin
- **Dynamic languages**: Some dynamic languages (e.g., untyped Python) have limited symbol accuracy
- **Build dependencies**: Some language servers require project build/setup
- **Large projects**: Initial LSP indexing can take time

## Error Handling

Common errors and solutions:

| Error | Cause | Solution |
|-------|-------|----------|
| "LSP server not found" | Language server not installed | Install required language server |
| "Symbol not found" | Symbol doesn't exist or wrong name | Use `list_symbols` to find correct name |
| "Multiple symbols found" | Ambiguous symbol name | Include more context or use qualified name |
| "Edit failed" | Invalid syntax or location | Verify symbol location and syntax |

## Security Considerations

- Serena runs with the same permissions as the calling agent
- File writes are performed directly (no sandbox)
- LSP servers execute with user permissions
- Review all edits before applying in production codebases

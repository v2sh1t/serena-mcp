---
name: serena-mcp
description: Semantic code retrieval and editing using Serena MCP server. Automatically provides IDE-like symbol-level code operations including find_symbol, find_referencing_symbols, insert_after_symbol, rename_symbol, and more. Use this skill when working with codebases that require: (1) Finding specific functions, classes, or symbols by name, (2) Finding all references to a symbol, (3) Making precise symbol-level code edits, (4) Navigating complex codebases efficiently, (5) Any semantic code operations beyond simple string replacement. This skill works with 30+ programming languages via LSP integration.
---

# Serena MCP

Serena is a powerful coding agent toolkit that provides IDE-like semantic code retrieval and editing capabilities. It works directly on your codebase at the symbol level, eliminating the need to read entire files or perform grep-like searches.

## Installation

Serena MCP is installed via uvx:

```bash
uvx --from git+https://github.com/oraios/serena serena start-mcp-server
```

See [references/setup.md](references/setup.md) for detailed setup instructions for Claude Code, Claude Desktop, and other MCP clients.

## Core Tools

### Symbol Discovery

- **`find_symbol`** - Locate any symbol (function, class, method, variable) by name across the entire codebase
- **`list_symbols`** - List all symbols in a file or directory
- **`find_referencing_symbols`** - Find all references/usages of a specific symbol
- **`find_symbols_with_hierarchy`** - Discover symbols with their hierarchical relationships

### Symbol Editing

- **`insert_after_symbol`** - Insert code immediately after a symbol definition
- **`replace_symbol`** - Replace an entire symbol definition
- **`rename_symbol`** - Rename a symbol and update all its references automatically
- **`delete_symbol`** - Remove a symbol and clean up its references

### Code Navigation

- **`get_symbol_location`** - Get the file path and line number of any symbol
- **`get_symbol_context`** - Retrieve surrounding context for a symbol

## Language Support

Serena supports 30+ programming languages via LSP, including:

- **Popular**: Python, JavaScript, TypeScript, Java, C#, C/C++, Go, Rust, PHP, Ruby
- **Others**: Bash, Kotlin, Swift, Scala, Haskell, Lua, Perl, PowerShell, R, MATLAB, Fortran, and more

See [references/languages.md](references/languages.md) for complete language list and any additional requirements.

## When to Use Serena

**Use Serena when:**
- Working with large or complex codebases
- Need to find specific functions, classes, or methods
- Making precise code edits that respect code structure
- Navigating unfamiliar codebases
- Need to understand code relationships and dependencies

**May not need Serena when:**
- Working with very small projects (1-2 files)
- Creating code from scratch (no existing structure)
- Simple file-level operations are sufficient

## Usage Patterns

### Finding a Function

```
Use find_symbol to locate the "processPayment" function
```

### Finding All References

```
Find all symbols that reference the "UserConfig" class
```

### Making Precise Edits

```
Insert a new parameter after the "data" parameter in the handleSubmit function
```

### Renaming Safely

```
Rename the "oldMethod" symbol to "newMethod" and update all references
```

## Best Practices

1. **Start with symbol discovery** - Use `find_symbol` or `list_symbols` to understand what's available
2. **Check references before editing** - Use `find_referencing_symbols` to understand impact
3. **Use semantic edits over string replacement** - Prefer `replace_symbol` over text substitution
4. **Leverage hierarchy** - Use `find_symbols_with_hierarchy` to understand class/function relationships

## Technical Details

Serena operates by integrating with language servers (LSP) or the Serena JetBrains plugin. This provides:
- Symbol-level understanding of code structure
- Cross-file reference tracking
- Accurate symbol location and context
- Language-aware code analysis

For more information, see [references/technical.md](references/technical.md).

# Serena Language Support

Serena supports 30+ programming languages through LSP (Language Server Protocol) integration.

## Fully Supported Languages

| Language | LSP Used | Notes |
|----------|----------|-------|
| Python | python-lsp-server / pylsp | May require `pip install python-lsp-server` |
| JavaScript | typescript-language-server | Via TypeScript |
| TypeScript | typescript-language-server | Built-in |
| Java | jdtls | Requires Eclipse JDT.LS |
| C# | omnisharp | Requires OmniSharp |
| C/C++ | clangd | Requires LLVM clangd |
| Go | gopls | Requires `go install golang.org/x/tools/gopls` |
| Rust | rust-analyzer | Requires `rustup component add rust-analyzer` |
| PHP | intelephense | Built-in |
| Ruby | solargraph | Requires `gem install solargraph` |
| Kotlin | kotlin-language-server | Requires separate install |
| Swift | sourcekit-lsp | Included with Xcode |
| Scala | metals | Requires Coursier setup |
| Haskell | hls | Requires GHCup install |
| Lua | lua-language-server | Requires separate install |
| Bash | bash-language-server | Requires `npm install -g bash-language-server` |
| PowerShell | powershell-editor-services | Built-in on Windows |
| R | r-languageserver | Requires `install.packages("languageserver")` |
| MATLAB | matlab-language-server | Requires MATLAB |
| Fortran | fortls | Requires `pip install fortls` |
| Dart | dart_analysis_server | Via Flutter/Dart SDK |
| Elixir | elixir-ls | Requires mix install |
| Elm | elm-language-server | Requires `npm install -g elm-language-server` |
| Erlang | erlang-ls | Requires rebar3 |
| Julia | julia-lsp | Built-in with Julia |
| Perl | perl-language-server | Requires cpan install |
| Markdown | marksman | Built-in |
| TOML | taplo | Built-in |
| YAML | yaml-language-server | Built-in |
| Zig | zls | Requires Zig install |
| Nix | nil-lang | Requires nix install |

## Alternative: JetBrains Plugin

For the most robust experience, use the **Serena JetBrains Plugin** which supports all JetBrains IDE languages:

- IntelliJ IDEA (Java, Kotlin, etc.)
- PyCharm (Python)
- WebStorm (JavaScript/TypeScript)
- PhpStorm (PHP)
- RubyMine (Ruby)
- GoLand (Go)
- CLion (C/C++)
- Android Studio

Get the plugin from the JetBrains Marketplace.

## Checking Language Server Availability

To verify a language server is available:

```bash
# Check Python
python-lsp-server --version

# Check TypeScript
tsserver --version

# Check Go
gopls version

# Check Rust
rust-analyzer --version
```

## Project Auto-Detection

Serena automatically detects the project type and activates the appropriate language server based on:
- File extensions (`.py`, `.ts`, `.go`, etc.)
- Configuration files (`pyproject.toml`, `package.json`, `go.mod`, etc.)
- Directory structure (common project layouts)

## Performance Considerations

- **Large projects**: Language servers index all files, initial startup may take 10-30 seconds
- **Memory usage**: Each language server typically uses 100-500MB RAM
- **Multi-language projects**: Serena can run multiple language servers simultaneously

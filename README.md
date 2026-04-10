# vscode-crowdcontrol

[![CI](https://github.com/mikemackintosh/vscode-crowdcontrol/actions/workflows/ci.yml/badge.svg)](https://github.com/mikemackintosh/vscode-crowdcontrol/actions/workflows/ci.yml)

A Visual Studio Code extension for the
[CrowdControl](https://github.com/mikemackintosh/crowdcontrol) policy
language. Syntax highlighting, diagnostics, hover documentation, and
completion for `.cc` files via the `cc-lsp` language server.

## Features

- **Syntax highlighting** — keywords (`forbid`/`warn`/`permit`/`unless`),
  operators, strings with `{interpolation}`, comments, field paths,
  numbers, booleans. Uses a TextMate grammar under the hood.
- **Diagnostics** — real-time parse-error reporting with line/column
  positions as you type.
- **Hover** — documentation for all keywords, operators, and
  built-in functions.
- **Completion** — context-aware suggestions for rule blocks,
  conditions, and field paths.

## Install

### 1. Install the `cc-lsp` language server

```bash
go install github.com/mikemackintosh/crowdcontrol/cmd/cc-lsp@latest
```

Or grab a pre-built binary from the
[crowdcontrol releases](https://github.com/mikemackintosh/crowdcontrol/releases).

Make sure `cc-lsp` is on your PATH, or set `crowdcontrol.lsp.path`
in VS Code settings to the absolute path of the binary.

### 2. Install the extension

**Option A — VS Code Marketplace** *(coming soon)*:

```
ext install mikemackintosh.crowdcontrol-policy-language
```

**Option B — build from source**:

```bash
git clone https://github.com/mikemackintosh/vscode-crowdcontrol
cd vscode-crowdcontrol
npm install
npm run compile
```

Then in VS Code:

1. Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Run `Extensions: Install from VSIX...`
3. Or symlink the folder into your extensions directory:
   ```bash
   ln -s "$PWD" ~/.vscode/extensions/mikemackintosh.crowdcontrol-policy-language
   ```

## Settings

| Setting                      | Default   | Description                                   |
| ---------------------------- | --------- | --------------------------------------------- |
| `crowdcontrol.lsp.path`      | `cc-lsp`  | Path to the cc-lsp binary                     |
| `crowdcontrol.lsp.enabled`   | `true`    | Enable/disable the language server            |

## File extension conflict with C++

`.cc` is also a common C++ source extension. If you have a C/C++
extension installed (clangd or the Microsoft C/C++ extension), it
may compete with this one. To force CrowdControl as the language
for a workspace:

```jsonc
// .vscode/settings.json
{
  "files.associations": {
    "*.cc": "crowdcontrol"
  }
}
```

## Syntax at a glance

```crowdcontrol
# Forbid with metadata, conditions, unless, and message
forbid "no-public-prod-storage" {
  description "Production storage must not be public"
  owner       "platform-security"

  resource.type == "storage_bucket"
  resource.environment == "production"
  resource.acl in ["public-read", "public-read-write"]

  unless user.groups contains "platform-oncall"

  message "{user.name} cannot make {resource.name} public in prod"
}

# Aggregate check using count()
forbid "blast-radius" {
  count(plan.destroys) > 5
  message "too many destroys ({count(plan.destroys)})"
}

# Non-blocking warning
warn "large-change" {
  count(plan.creates) > 20
  message "large change: {count(plan.creates)} resources"
}

# Permit — emits a message when its conditions match
permit "platform-team-override" {
  user.groups contains "platform-oncall"
  request.labels contains "emergency"
  message "approved as emergency override"
}
```

See the [language specification](https://github.com/mikemackintosh/crowdcontrol/blob/main/SPEC.md)
for the full grammar and semantics.

## Related repositories

| Repo | Role |
| --- | --- |
| [crowdcontrol](https://github.com/mikemackintosh/crowdcontrol) | The language itself — parser, evaluator, `cc` CLI, `cc-lsp`, SDKs in 6 languages |
| [zed-crowdcontrol](https://github.com/mikemackintosh/zed-crowdcontrol) | The equivalent extension for the Zed editor |
| [tree-sitter-crowdcontrol](https://github.com/mikemackintosh/tree-sitter-crowdcontrol) | The tree-sitter grammar (used by Zed / Neovim / Helix) |

## License

[MIT](LICENSE)

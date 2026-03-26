# Claude Plugin Importer for Copilot CLI

A Copilot CLI plugin that helps you browse Claude marketplaces and install Claude plugins into GitHub Copilot CLI.

## Key discovery

Copilot CLI can install many Claude plugins directly because it supports:

- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `commands/`, `skills/`, `agents/`, `hooks.json`, and `.mcp.json`

That means the safest path is:

1. Try `copilot plugin install ...` first
2. Only convert/adapt the plugin if direct install fails

## Installation

Use the official installer from GitHub:

```bash
copilot plugin install torosent/claude-plugin-importer
```

This works from the repository root because it contains `plugin.json`, `skills/`,
and `agents/`, so no `:path` suffix is needed.

Update or remove it later with:

```bash
copilot plugin update claude-plugin-importer
copilot plugin uninstall claude-plugin-importer
```

### Local development

```bash
copilot plugin install /Users/torosent/projects/claude-plugin-importer
```

Or from another local checkout:

```bash
copilot plugin install /path/to/claude-plugin-importer
```

Do **not** hand-edit `~/.copilot/config.json`.

## Usage

### Interactive browsing

```text
Browse the Claude plugin marketplace and help me pick something to install
```

```text
Browse plugins from anthropics/claude-plugins-official
```

### Direct install

```text
Install code-review from anthropics/claude-plugins-official
```

```text
Import the Claude plugin from https://github.com/someuser/some-plugin
```

## How it works

### First choice: direct install

For marketplace plugins, the importer resolves the plugin's `source` path from `marketplace.json` and installs it with:

```bash
copilot plugin install OWNER/REPO:PATH/TO/PLUGIN
```

For example:

```bash
copilot plugin install anthropics/claude-plugins-official:plugins/frontend-design
```

### Fallback: adapt then install

If direct install fails, the importer clones the plugin, adapts the manifest or file layout if needed, stages the result locally, then installs the staged plugin with:

```bash
copilot plugin install /path/to/staged-plugin
```

## Supported sources

- `anthropics/claude-plugins-official`
- Any GitHub repo with `.claude-plugin/marketplace.json` or `marketplace.json`
- Any direct GitHub repo or local path containing a Claude plugin

## Notes

- Most official Claude plugins do **not** need conversion
- The importer should never mutate Copilot's config by hand
- If a plugin truly needs project-local extraction instead of user-level installation, export its skills and agents into the current repo only when the user explicitly asks

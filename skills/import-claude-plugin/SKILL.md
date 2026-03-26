---
name: import-claude-plugin
description: Browse Claude marketplaces and install Claude Code plugins in Copilot CLI. Always try direct `copilot plugin install` first, and only adapt a plugin locally if direct install fails.
---

# Import Claude Plugin

Install Claude Code plugins into Copilot CLI.

## When to use

Use this skill when the user wants to:

- browse a Claude marketplace
- install a Claude plugin in Copilot CLI
- import a plugin from a GitHub repo or marketplace entry
- adapt a Claude plugin only if direct install fails

Trigger phrases:

- `browse claude marketplace`
- `install claude plugin`
- `import claude plugin`
- `migrate claude plugin`

## Core rule

**Always try a direct Copilot install first.**

Copilot CLI already supports:

- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `commands/`
- `skills/`
- `agents/`
- `hooks.json`
- `.mcp.json`

That means many Claude plugins install cleanly with no conversion at all.

Do **not** hand-edit `~/.copilot/config.json` or copy files into Copilot state directories manually.

## Workflow

### Step 1: Resolve the source

If the user gives a marketplace repo, fetch:

```bash
curl -sL "https://raw.githubusercontent.com/{owner}/{repo}/main/.claude-plugin/marketplace.json" || \
curl -sL "https://raw.githubusercontent.com/{owner}/{repo}/main/marketplace.json"
```

Find the selected plugin's `source` field.

Examples:

- `plugins/code-review`
- `plugins/frontend-design`
- `external_plugins/some-plugin`

Build a Copilot install spec:

```text
{owner}/{repo}:{source_path}
```

If the user gives a direct GitHub repo or local path, use that directly as the install spec.

### Step 2: Attempt direct install

Run the official installer:

```bash
copilot plugin install "{install_spec}"
```

If the plugin is already installed and the source did not change, prefer:

```bash
copilot plugin update "{plugin_name}"
```

If the source changed or update is not appropriate:

```bash
copilot plugin uninstall "{plugin_name}"
copilot plugin install "{install_spec}"
```

### Step 3: Verify

After install, verify with:

```bash
copilot plugin list
```

If present, stop here and report success. Mention that the plugin was installed **directly** with no conversion.

## Fallback adaptation path

Only use this path if direct install fails.

### Step 4: Clone and inspect

```bash
TMPDIR=$(mktemp -d)
git clone --depth 1 "https://github.com/{owner}/{repo}.git" "$TMPDIR/repo"
PLUGIN_SRC="$TMPDIR/repo/{source_path}"
```

Inspect:

```bash
find "$PLUGIN_SRC" -maxdepth 4 -type f | sort
cat "$PLUGIN_SRC/.claude-plugin/plugin.json" 2>/dev/null || cat "$PLUGIN_SRC/plugin.json"
```

### Step 5: Stage a stable adapted copy

Stage into a stable local source directory so future `copilot plugin update` has something durable to reference:

```bash
STAGED_DIR="$HOME/.copilot/imported-claude-plugins/{plugin-name}"
rm -rf "$STAGED_DIR"
mkdir -p "$STAGED_DIR"
```

### Step 6: Adapt only what is necessary

Prefer minimal changes.

#### 6a. Manifest

Copilot can already read manifests from `.claude-plugin/plugin.json`, but if install failed because the manifest location or fields were incompatible, generate a root `plugin.json` with only the supported fields you actually need:

```json
{
  "name": "{plugin-name}",
  "description": "{description}",
  "version": "{version}",
  "author": { "name": "{author_name}" },
  "license": "{license_or_MIT}",
  "keywords": ["imported-from-claude"],
  "category": "{category}",
  "commands": "commands/",
  "skills": "skills/",
  "agents": "agents/",
  "hooks": "hooks.json",
  "mcpServers": ".mcp.json"
}
```

Only include component path fields that actually exist.

#### 6b. Commands, skills, agents

Keep existing structures when they already match Copilot conventions:

- `commands/*.md`
- `skills/<name>/SKILL.md`
- `agents/*.agent.md`

Adapt only if needed:

- rename agent markdown files to `*.agent.md`
- normalize skill directories to `skills/<name>/SKILL.md`

#### 6c. Hooks and MCP

- copy `hooks.json` if already compatible
- copy `.mcp.json` directly

#### 6d. Supporting files

Copy any required scripts, templates, or server code.

### Step 7: Install the staged plugin

Use the official installer again:

```bash
copilot plugin install "$STAGED_DIR"
```

Then verify:

```bash
copilot plugin list
```

### Step 8: Cleanup

Remove only temporary clone directories:

```bash
rm -rf "$TMPDIR"
```

Do not remove the staged plugin source if it was used for installation.

## Reporting

When finished, clearly state which path was used:

- `Installed directly from Claude source`
- `Installed after local adaptation`

Include:

- plugin name
- source repo/spec
- whether a fallback conversion was required
- any compatibility warnings

## Notes

- Many official Claude plugins from `anthropics/claude-plugins-official` install directly with commands like:

```bash
copilot plugin install "anthropics/claude-plugins-official:plugins/code-review"
copilot plugin install "anthropics/claude-plugins-official:plugins/frontend-design"
```

- If the user explicitly wants project-local extraction instead of user-level plugin installation, do not use `copilot plugin install`. Instead, export the relevant skills and agents into the current repository only after confirming that preference.

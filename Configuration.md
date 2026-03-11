# Configuration Guide

This guide covers all configuration options for `aimgr`, including repository path customization and installation targets.

## Config File Location

`aimgr` uses XDG Base Directory standards for configuration:

- **Default location**: `~/.config/aimgr/aimgr.yaml`
- **Custom location**: Use `--config` flag

The config file is automatically created when you first run commands that need configuration.

## Config File Format

The config file uses YAML format with two main sections:

```yaml
# Installation configuration
install:
  targets: [claude, opencode]

# Repository configuration
repo:
  path: ~/.local/share/ai-config/repo
```

---

## Repository Path Configuration

By default, `aimgr` stores resources in `~/.local/share/ai-config/repo` (XDG data directory). You can customize this location.

### Precedence Rules

The repository path is determined using this precedence order (highest to lowest):

1. **`AIMGR_REPO_PATH` environment variable** (highest priority)
2. **`repo.path` in config file** (`~/.config/aimgr/aimgr.yaml`)
3. **XDG default** (`~/.local/share/ai-config/repo`)

Each level overrides all levels below it.

### Option 1: Config File (Recommended)

Set `repo.path` in your config file for a persistent custom location:

```yaml
repo:
  path: ~/my-custom-repo

install:
  targets:
    - claude
```

**Benefits:**
- ✅ Persistent across all sessions
- ✅ Version controllable
- ✅ Supports path expansion (tilde, relative paths)

### Option 2: Environment Variable

Set `AIMGR_REPO_PATH` to override the config file:

```bash
# Temporary (current session only)
export AIMGR_REPO_PATH=/path/to/custom/repo
aimgr list

# Permanent (add to shell profile)
echo 'export AIMGR_REPO_PATH=~/my-repo' >> ~/.bashrc
```

**Benefits:**
- ✅ Overrides all other settings (highest priority)
- ✅ Easy to set temporarily for testing
- ✅ Works in CI/CD environments

### Option 3: XDG Default

If no custom path is configured, `aimgr` uses:

```
~/.local/share/ai-config/repo/
```

### Path Expansion

All custom paths support expansion and normalization:

#### Tilde Expansion

```yaml
repo:
  path: ~/my-repo
# Expands to: /home/username/my-repo
```

#### Relative Paths

```yaml
repo:
  path: ./repo
# Converts to: /home/username/project/repo (from current directory)
```

#### Absolute Paths

```yaml
repo:
  path: /opt/ai-resources
# Used directly: /opt/ai-resources
```

---

## Installation Targets

Configure which AI tools to install resources to by default:

```yaml
install:
  targets:
    - claude
    - opencode
    - copilot
```

**Valid tools:**
- `claude` - Claude Code (`.claude/` directories)
- `opencode` - OpenCode (`.opencode/` directories)
- `copilot` or `vscode` - VSCode / GitHub Copilot (`.github/skills/`, skills only)
- `windsurf` - Windsurf (`.windsurf/skills/`, skills only)

### Setting Targets via CLI

```bash
# Set single target
aimgr config set install.targets claude

# Set multiple targets
aimgr config set install.targets claude,opencode

# Get current setting
aimgr config get install.targets
```

---

## Field Mappings

Different AI tools require different values for resource fields. Field mappings let you define logical values that get transformed to tool-specific values.

### Quick Example

Common use case - mapping model names:

```yaml
# ~/.config/aimgr/aimgr.yaml
install:
  targets:
    - claude
    - opencode

mappings:
  skill:
    model:
      sonnet-4.5:
        opencode: "langdock/claude-sonnet-4-5"
        claude: "claude-sonnet-4"
```

With this configuration, a skill with `model: sonnet-4.5` will be transformed to use the appropriate model name for each tool.

### Config Schema

```yaml
mappings:
  skill:
    model:
      sonnet-4.5:
        opencode: "langdock/claude-sonnet-4-5"
        claude: "claude-sonnet-4"
      null:  # Maps missing/empty field
        opencode: "langdock/default-model"
  agent:
    model:
      # Same structure
  command:
    model:
      # Same structure
```

---

## Complete Example

Here's a complete example config file:

```yaml
# ~/.config/aimgr/aimgr.yaml

# Default installation targets (required)
install:
  targets:
    - claude
    - opencode

# Repository location (optional)
repo:
  path: ~/ai-resources

# Field mappings for tool-specific values (optional)
mappings:
  skill:
    model:
      sonnet-4.5:
        opencode: "langdock/claude-sonnet-4-5"
        claude: "claude-sonnet-4"
```

---

## Configuration Examples

### Example 1: Developer with Custom Repo

```yaml
repo:
  path: ~/dev/ai-repo

install:
  targets:
    - claude
    - opencode
```

### Example 2: Team with Shared Network Location

```yaml
repo:
  path: /mnt/shared/ai-resources

install:
  targets:
    - claude
```

### Example 3: CI/CD Environment

Use environment variable for dynamic paths:

```bash
export AIMGR_REPO_PATH=/tmp/ci-ai-repo
aimgr repo add gh:myorg/resources
aimgr install skill/linter
```

---

## Troubleshooting

### Config file not found

**Error:**
```
Error: no config found
```

**Solution:**

```bash
mkdir -p ~/.config/aimgr
cat > ~/.config/aimgr/aimgr.yaml << 'EOF'
install:
  targets:
    - claude
EOF
```

### Custom repo path not working

**Symptom:** Resources going to default location

**Solution:**

Check environment variable precedence:

```bash
# 1. Check environment variable (highest priority)
echo $AIMGR_REPO_PATH

# 2. Check config file
cat ~/.config/aimgr/aimgr.yaml

# 3. Verify actual path
aimgr repo info
```

### Permission denied

**Error:**
```
Error: failed to create repo directory: permission denied
```

**Solution:**

Ensure you have write permissions:

```bash
# Check permissions
ls -ld ~/my-repo

# Fix permissions
chmod 755 ~/my-repo
```

---

## See Also

- [[Getting Started]] - First steps with aimgr
- [[Sources]] - Managing resource sources
- [[Supported Tools]] - Tool support details

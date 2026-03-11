# Sources Guide

This guide explains how to manage sources in your aimgr repository. Sources are locations (local paths or remote URLs) containing AI resources.

---

## Source Syntax

Every source requires an **explicit prefix or scheme**. There is no implicit format guessing.

### Quick Reference

| Format | Example | Type |
|--------|---------|------|
| `gh:owner/repo` | `gh:my-org/ai-tools` | GitHub |
| `gh:owner/repo@ref` | `gh:my-org/ai-tools@v1.0.0` | GitHub (pinned) |
| `gh:owner/repo/path` | `gh:my-org/ai-tools/skills` | GitHub (subpath) |
| `https://host/path` | `https://github.com/owner/repo` | HTTPS Git |
| `local:path` | `local:./my-resources` | Local directory |

### GitHub Shorthand

The `gh:` prefix is a convenience for GitHub:

```bash
gh:owner/repo                  # → https://github.com/owner/repo
gh:owner/repo@v1.0.0           # Pinned to tag v1.0.0
gh:owner/repo@main             # Pinned to branch main
gh:owner/repo/skills           # Resources in skills/ directory
gh:owner/repo@v1.0.0/skills    # Version + subpath
```

### HTTPS / HTTP URLs

Use full URLs for **any Git host**:

```bash
https://github.com/owner/repo
https://gitlab.com/group/project
https://bitbucket.org/org/repo
http://git.internal.company.com/team/resources
```

### SSH URLs

Use SSH URLs when configured with SSH keys:

```bash
git@github.com:owner/repo.git
git@gitlab.com:group/project.git
```

### Local Paths

Use the `local:` prefix for filesystem directories:

```bash
local:./my-resources           # Relative path
local:~/my-skills              # Home directory
local:/home/user/my-skills     # Absolute path
```

Local sources are **symlinked** (not copied), so changes reflect immediately.

### Common Mistakes

```bash
# WRONG — bare owner/repo is ambiguous
aimgr repo add my-org/ai-tools
# → Error: use "gh:my-org/ai-tools" or provide a full URL

# WRONG — bare path without local: prefix
aimgr repo add ./my-resources
# → Error: use "local:./my-resources"

# CORRECT
aimgr repo add gh:my-org/ai-tools
aimgr repo add local:./my-resources
```

---

## Overview

**aimgr** uses a **repository-local** approach. Each repository tracks its own sources in an `ai.repo.yaml` manifest file, which is version-controlled and portable.

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Source** | A location (path or URL) containing AI resources |
| **ai.repo.yaml** | Manifest file tracking all configured sources |
| **Symlink Mode** | Local sources - live editing, no copying |
| **Copy Mode** | Remote sources - versioned, copied to repository |

### Benefits

- **Self-contained repositories**: All source info in the repository
- **Git-tracked manifests**: Share via version control
- **Automatic synchronization**: Re-import with `aimgr repo sync`
- **Orphan cleanup**: Remove resources when sources are removed

---

## The ai.repo.yaml File

The `ai.repo.yaml` file is automatically created in your repository root. It tracks all sources and their metadata.

### File Format

```yaml
version: 1
sources:
  # Local source (symlink mode)
  - name: my-local-commands
    path: /home/user/my-resources
    
  # Remote source (copy mode)
  - name: agentskills-catalog
    url: https://github.com/agentskills/catalog
    ref: main
    subpath: resources
```

### Field Reference

| Field | Type | Description | Required |
|-------|------|-------------|----------|
| `version` | integer | Manifest format version (currently 1) | Yes |
| `sources` | array | List of source configurations | Yes |
| `name` | string | Unique identifier for source | Yes |
| `path` | string | Absolute path (local sources) | One of path/url |
| `url` | string | Git repository URL (remote sources) | One of path/url |
| `ref` | string | Git branch/tag/commit (remote sources) | No |
| `subpath` | string | Subdirectory within repository | No |
| `include` | array | Resource filter patterns | No |

---

## Local Sources

Local sources point to directories on your filesystem. Resources are **symlinked** for live editing.

### Adding Local Sources

```bash
# Add from local directory
aimgr repo add local:~/my-skills
aimgr repo add local:/opt/team-resources

# With custom name
aimgr repo add local:~/my-skills --name=personal-skills
```

### How Symlink Mode Works

1. Resources are discovered in source directory
2. Symbolic links are created pointing to original files
3. Changes appear instantly without re-importing

### Benefits

- **Live editing**: Changes appear immediately
- **No duplication**: Files stay in original location
- **Perfect for development**: Quick iteration

### Use Cases

- Local development and testing
- Personal resource collections
- Active development with rapid iteration

---

## Remote Sources

Remote sources point to Git repositories. Resources are **copied** to your repository.

### Adding Remote Sources

```bash
# Basic GitHub URL
aimgr repo add https://github.com/owner/repo

# With custom name
aimgr repo add https://github.com/owner/repo --name=community-tools
```

### How Copy Mode Works

1. Repository is cloned to workspace cache
2. Resources are discovered and copied
3. Source is tracked for future syncing

### Benefits

- **Stable, versioned resources**: Pin to specific versions
- **Works offline**: No network needed after import
- **Self-contained**: No external dependencies

### Use Cases

- Production environments
- Shared team resources
- Community packages
- Versioned collections

---

## Syncing and Updating Sources

The `repo sync` command re-imports resources from all configured sources.

### Basic Usage

```bash
# Sync all sources
aimgr repo sync

# Preview without changes
aimgr repo sync --dry-run

# Skip existing resources (don't overwrite)
aimgr repo sync --skip-existing
```

### When to Sync

- After upstream changes to remote repositories
- To refresh all sources at once
- After manually editing `ai.repo.yaml`
- To verify source availability

---

## Removing Sources

Use `repo drop-source` to remove a source and clean up its resources.

### Basic Usage

```bash
# Remove by name
aimgr repo drop-source my-source

# Preview what would be removed
aimgr repo drop-source my-source --dry-run
```

### Behavior

By default, `drop-source`:
1. Removes source entry from `ai.repo.yaml`
2. Deletes resources that came from that source (orphan cleanup)

Use `--keep-resources` to preserve resources:

```bash
aimgr repo drop-source my-source --keep-resources
```

---

## Commands Reference

### repo add

Import resources from a source and track it.

```bash
aimgr repo add <source> [flags]
```

**Options:**
- `--name=<name>` - Custom name for source
- `--filter=<pattern>` - Only import matching resources
- `--force` - Overwrite existing resources
- `--dry-run` - Preview without importing

### repo sync

Re-import resources from all configured sources.

```bash
aimgr repo sync [flags]
```

### repo drop-source

Remove a source and clean up orphaned resources.

```bash
aimgr repo drop-source <name> [flags]
```

### repo info

Display repository information including configured sources.

```bash
aimgr repo info
```

### repo show-manifest

Print the current `ai.repo.yaml`:

```bash
aimgr repo show-manifest > ai.repo.yaml
```

### repo apply-manifest

Import a shared manifest into local `ai.repo.yaml`:

```bash
aimgr repo apply-manifest ./ai.repo.yaml
aimgr repo apply-manifest https://example.com/platform/ai.repo.yaml
```

---

## Common Workflows

### Multi-Source Setup

```bash
# Add community resources
aimgr repo add gh:anthropics/skills --name=anthropic-skills

# Add company resources
aimgr repo add gh:mycompany/ai-resources --name=company-resources

# Add local development resources
aimgr repo add local:~/dev/my-skills --name=dev-skills

# Verify all sources
aimgr repo info
```

### Promoting Local to Remote

```bash
# Push local to GitHub
cd ~/dev/my-skills
git init && git add . && git commit -m "Initial"
git remote add origin https://github.com/myuser/my-skills.git
git push -u origin main && git tag v1.0.0 && git push origin v1.0.0

# Remove local source, add remote
aimgr repo drop-source my-skills --keep-resources
aimgr repo add gh:myuser/my-skills@v1.0.0 --name=my-skills --force
```

### Sharing Configuration

```bash
# Export your setup
aimgr repo show-manifest > ai.repo.yaml

# Others import it
aimgr repo apply-manifest ./ai.repo.yaml
aimgr repo sync
```

---

## Best Practices

### 1. Use Descriptive Names

```bash
# Good
aimgr repo add gh:owner/repo --name=community-pdf-tools

# Less clear
aimgr repo add gh:owner/repo  # → "repo"
```

### 2. Pin Remote Sources to Versions

```bash
# Stable
aimgr repo add gh:owner/repo@v1.2.0

# Risky
aimgr repo add gh:owner/repo  # Tracks latest
```

### 3. Use Filters for Selective Importing

```bash
# Only import skills
aimgr repo add gh:owner/all-resources --filter "skill/*"
```

### 4. Separate Development and Production

```yaml
# ai.repo.yaml
sources:
  # Production (versioned)
  - name: prod-resources
    url: https://github.com/company/resources
    ref: v2.1.0
    
  # Development (local)
  - name: dev-resources
    path: /home/user/dev/resources
```

### 5. Back Up ai.repo.yaml

```bash
# Version control it
cd ~/.local/share/ai-config/repo
git init && git add ai.repo.yaml && git commit -m "Backup"
```

---

## Troubleshooting

### Source Not Found After Moving

**Problem:** Local source was moved.

**Solution:**

```bash
# Edit ai.repo.yaml
vim ~/.local/share/ai-config/repo/ai.repo.yaml

# Or remove and re-add
aimgr repo drop-source my-skills --keep-resources
aimgr repo add local:/new/path/my-skills --force
```

### Remote Repository Unavailable

**Problem:** GitHub repo deleted or made private.

**Solution:**

```bash
# If temporarily unavailable
aimgr repo sync  # Other sources still sync

# If permanently unavailable
aimgr repo drop-source company-resources --keep-resources
```

### Authentication Failed

**Problem:** Cannot access private repository.

**Solution:**

```bash
# For HTTPS
git config --global credential.helper store

# For SSH
ssh -T git@github.com
```

---

## See Also

- [[Getting Started]] - First steps
- [[Pattern Matching]] - Filter pattern syntax
- [[Supported Tools]] - Tool support and formats

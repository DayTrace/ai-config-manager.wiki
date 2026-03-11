# Getting Started with aimgr

**aimgr** manages AI resources (commands, skills, agents) across multiple AI coding tools. It uses a centralized repository with symlink-based installation.

**Key concept:** Sources (tracked in `ai.repo.yaml`) provide resources, which you install into projects.

---

## Quick Start

```bash
# 1. Initialize your repository
aimgr repo init

# 2. Add a source (local directory or GitHub repo)
aimgr repo add gh:your-org/ai-tools

# 3. View what's available
aimgr repo list

# 4. Install resources into your project
cd ~/my-project
aimgr install skill/pdf-processing
```

### Bootstrap from a shared manifest (alternative to manual add)

If your team publishes an `ai.repo.yaml` at a central location, everyone else can bootstrap from that file:

```bash
# Shared manifest URL
aimgr repo apply-manifest https://example.com/platform/ai.repo.yaml

# Or a checked-out local copy
aimgr repo apply-manifest ./ai.repo.yaml
```

---

## Installation

### Using Go (Recommended)

The easiest way to install `aimgr` is using Go:

```bash
go install github.com/dynatrace-oss/ai-config-manager/v3/cmd/aimgr@latest
```

### From Source

```bash
# Clone the repository
git clone https://github.com/dynatrace-oss/ai-config-manager.git
cd ai-config-manager

# Build and install to ~/bin
make install

# Or just build (outputs to ./aimgr)
make build
```

### Verify Installation

```bash
aimgr --version
```

---

## First Steps

### 1. Configure Your AI Tool

Tell aimgr which AI tool(s) you're using:

```bash
aimgr config set install.targets claude          # Claude Code
aimgr config set install.targets opencode        # OpenCode
aimgr config set install.targets copilot         # VSCode / GitHub Copilot
aimgr config set install.targets claude,opencode # Multiple tools
```

### 2. Initialize Your Repository

```bash
aimgr repo init
```

This creates the repository directory and `ai.repo.yaml` manifest.

If you already have a shared manifest, use `aimgr repo apply-manifest <path-or-url>` instead.

### 3. Add Sources

Add a local directory:
```bash
aimgr repo add local:~/.claude/           # Existing tool directory
aimgr repo add local:~/my-resources/      # Your own resources
```

Add from GitHub:
```bash
aimgr repo add gh:your-org/ai-tools
aimgr repo add gh:your-org/ai-tools --filter "skill/*"  # Filtered
aimgr repo add gh:your-org/ai-tools@v1.0.0          # Specific version
```

**Note:** Local sources are symlinked (live editing). GitHub sources are copied.

### 4. View Your Resources

```bash
aimgr repo info              # View sources and status
aimgr repo list              # List all resources
aimgr repo list skill        # List only skills
```

---

## Core Commands

### Source Management

```bash
# Add sources
aimgr repo add local:~/my-resources/          # Local (symlinked)
aimgr repo add gh:owner/repo            # GitHub (copied)
aimgr repo add gh:owner/repo@v1.0.0     # Specific version

# Import one or more shared manifests
aimgr repo apply-manifest ./ai.repo.yaml
aimgr repo apply-manifest https://example.com/platform/ai.repo.yaml

# Show current ai.repo.yaml
aimgr repo show-manifest

# Update from sources
aimgr repo sync

# View sources
aimgr repo info

# Remove a source
aimgr repo drop-source source-name
```

### Project Usage

Install resources into your project:
```bash
cd ~/my-project
aimgr install skill/pdf-processing
aimgr install command/my-command agent/code-reviewer  # Multiple
aimgr install "skill/*"                               # Pattern
```

List installed resources:
```bash
aimgr list
```

Uninstall resources (removes from project, keeps in repository):
```bash
aimgr uninstall skill/pdf-processing
```

**Packages** install multiple related resources at once:
```bash
aimgr install package/web-dev-tools
```

### Verify and Repair

Check your project for installation issues:
```bash
aimgr verify                              # Diagnose issues (read-only)
aimgr repair                              # Fix broken symlinks, install missing resources
aimgr repair --reset                      # Also remove unmanaged files
aimgr repair --prune-package              # Also clean stale manifest entries
aimgr repair --reset --prune-package --force  # Full cleanup, no prompts
```

Fix repository metadata:
```bash
aimgr repo repair                         # Fix missing/orphaned metadata
aimgr repo repair --dry-run               # Preview what would be fixed
```

---

## Useful Options

Preview operations before executing:
```bash
aimgr repo add local:~/resources/ --dry-run
aimgr repo sync --dry-run
```

Overwrite existing resources:
```bash
aimgr repo add local:~/resource/ --force
aimgr install skill/foo --force
```

---

## Common Workflows

### Workflow 1: Individual Developer

Set up resources for personal use:

```bash
# 1. Configure for your tool
aimgr config set install.targets claude

# 2. Add your personal resources
aimgr repo add local:~/my-skills --name=personal

# 3. Install in projects
cd ~/project1
aimgr install skill/my-skill
```

### Workflow 2: Team with Shared Resources

Share resources across a team:

```bash
# 1. Team publishes resources to GitHub
git push https://github.com/myteam/ai-resources

# 2. Each team member bootstraps from shared manifest
aimgr repo apply-manifest https://example.com/team/ai.repo.yaml
aimgr repo sync

# 3. Install in projects
aimgr install package/web-dev-tools
```

### Workflow 3: Multi-Tool Setup

Install for multiple AI tools:

```bash
# 1. Configure for multiple tools
aimgr config set install.targets claude,opencode

# 2. Add resources
aimgr repo add gh:owner/resources

# 3. Install - automatically targets both tools
aimgr install skill/pdf-processing
```

---

## Next Steps

- **[[Configuration]]** - Configure repository path and installation targets
- **[[Sources]]** - Detailed guide to managing sources
- **[[Pattern Matching]]** - Advanced pattern syntax for filtering
- **[[Troubleshooting]]** - Common issues and solutions

## Getting Help

- **Command help:** `aimgr --help` or `aimgr <command> --help`
- **Documentation:** Check the wiki pages
- **Issues:** [Report bugs on GitHub](https://github.com/dynatrace-oss/ai-config-manager/issues)
- **Discussions:** [Ask questions on GitHub](https://github.com/dynatrace-oss/ai-config-manager/discussions)

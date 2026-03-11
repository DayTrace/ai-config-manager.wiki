# aimgr Wiki

Welcome to the **aimgr** (AI Config Manager) wiki! This is a comprehensive guide for managing AI resources (commands, skills, agents, and packages) across multiple AI coding tools.

## What is aimgr?

**aimgr** is a command-line tool (written in Go 1.25.6) that helps you:

- 📦 **Discover** AI resources from GitHub, local directories, and other sources
- 🔗 **Install** resources into your projects with symlink-based installation
- 🤖 **Manage** resources across Claude Code, OpenCode, GitHub Copilot, and Windsurf
- 🌐 **Share** resources via centralized repositories
- ✅ **Validate** resource formats automatically

## Quick Start

```bash
# Install aimgr
go install github.com/dynatrace-oss/ai-config-manager/v3/cmd/aimgr@latest

# Configure your AI tool
aimgr config set install.targets claude

# Initialize repository
aimgr repo init

# Add resources from GitHub
aimgr repo add gh:dynatrace-oss/ai-config-manager

# List available resources
aimgr repo list

# Install into your project
cd ~/my-project
aimgr install skill/my-skill
```

## Supported AI Tools

| Tool | Commands | Skills | Agents | Directory |
|------|----------|--------|--------|-----------|
| **Claude Code** | ✅ | ✅ | ✅ | `.claude/` |
| **OpenCode** | ✅ | ✅ | ✅ | `.opencode/` |
| **GitHub Copilot / VSCode** | ❌ | ✅ | ❌ | `.github/skills/` |
| **Windsurf** | ❌ | ✅ | ❌ | `.windsurf/skills/` |

## Core Concepts

### Resources

AI resources are tools that extend your coding assistant. aimgr supports four types:

- **Skills** - Reusable capabilities (SKILL.md format)
- **Commands** - Custom CLI commands (.md format)
- **Agents** - AI personas with custom instructions (.md format)
- **Packages** - Collections of related resources

### Sources

Sources are locations where resources are stored:

- **Local** - Directories on your filesystem (symlinked, live editing)
- **Remote** - Git repositories like GitHub (copied, versioned)

Sources are tracked in `ai.repo.yaml` manifest file.

### Installation Targets

Installation targets specify which AI tools to install resources for by default:

```bash
aimgr config set install.targets claude,opencode
```

## Documentation

### User Guide

**Start here if you want to use aimgr:**

- [[Getting Started]] - Installation, first steps, and common operations
- [[Configuration]] - Configure repository path and installation targets
- [[Sources]] - Manage local and remote resource sources
- [[Repairing Resources]] - Fix broken installations and clean up projects

### Reference

**Technical reference for syntax and specifications:**

- [[Pattern Matching]] - Use glob patterns to filter and install resources
- [[Output Formats]] - JSON, YAML, table output for scripting
- [[Supported Tools]] - Tool compatibility and external documentation
- [[Troubleshooting]] - Common issues and solutions

### For Developers

**Guides for contributing to aimgr:**

- [[Architecture]] - System design and component structure
- [[Code Style]] - Naming conventions and best practices
- [[Testing]] - Test guidelines and patterns
- [[Development Environment]] - Setup for local development

## Common Tasks

### Add resources from GitHub

```bash
# Add specific repository
aimgr repo add gh:owner/repo

# Add with version pinning
aimgr repo add gh:owner/repo@v1.0.0

# Add specific directory
aimgr repo add gh:owner/repo/skills/frontend
```

### Install resources

```bash
# Install specific resource
aimgr install skill/pdf-processing

# Install multiple resources
aimgr install command/test agent/code-reviewer

# Install with pattern
aimgr install "skill/*"
```

### Manage sources

```bash
# View all sources
aimgr repo info

# Sync all sources
aimgr repo sync

# Remove a source
aimgr repo drop-source source-name
```

### Verify and repair

```bash
# Check for issues
aimgr verify

# Fix broken symlinks
aimgr repair

# Full cleanup
aimgr repair --reset --force
```

## Project Links

- **GitHub Repository**: https://github.com/dynatrace-oss/ai-config-manager
- **Releases**: https://github.com/dynatrace-oss/ai-config-manager/releases
- **Issues**: https://github.com/dynatrace-oss/ai-config-manager/issues
- **AgentSkills.io**: https://agentskills.io/ (Community skill format specification)

## Getting Help

- **Documentation**: Check the wiki pages above
- **Command Help**: `aimgr --help` or `aimgr <command> --help`
- **Issues**: Report bugs or request features on [GitHub Issues](https://github.com/dynatrace-oss/ai-config-manager/issues)
- **Discussions**: Ask questions on [GitHub Discussions](https://github.com/dynatrace-oss/ai-config-manager/discussions)

## Key Features

✅ **Multi-Tool Support** - Works with Claude Code, OpenCode, GitHub Copilot, and Windsurf  
✅ **Symlink Installation** - No duplication, live editing for local sources  
✅ **Pattern Matching** - Install multiple resources with glob patterns  
✅ **Workspace Caching** - 10-50x faster operations with Git repository caching  
✅ **Format Validation** - Automatic validation of resource formats  
✅ **Package Support** - Group related resources together  
✅ **Source Tracking** - Manage resources via `ai.repo.yaml` manifest  

---

**Last updated**: 2026-03-11  
**Version**: Latest  
**License**: MIT

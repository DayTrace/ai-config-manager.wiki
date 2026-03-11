# Architecture Guide

This document describes the system design and component structure of aimgr.

---

## High-Level Overview

aimgr is built as a CLI tool that manages AI resources across multiple tools.

```
User Commands (CLI)
        ↓
Resource Management (repo, install, uninstall)
        ↓
Repository Layer (local storage, git tracking)
        ↓
Discovery Engine (find resources in sources)
        ↓
Installation Layer (symlink/copy operations)
        ↓
Tool-Specific Handlers (Claude, OpenCode, Copilot, Windsurf)
```

---

## Package Structure

```
aimgr/
├── cmd/                          # CLI entry points
│   └── aimgr/                    # Main CLI application
│       └── main.go
├── pkg/                          # Core packages
│   ├── config/                   # Configuration management
│   ├── discovery/                # Resource discovery
│   ├── installation/             # Installation logic
│   ├── repository/               # Repository management
│   ├── resource/                 # Resource types
│   ├── pattern/                  # Pattern matching
│   ├── git/                      # Git operations
│   └── validation/               # Format validation
├── internal/                     # Internal utilities
├── test/                         # Tests
└── docs/                         # Documentation
```

---

## Core Components

### 1. Configuration (`pkg/config/`)

Manages user configuration and settings.

**Responsibilities:**
- Load/save config files (XDG directories)
- Path expansion and normalization
- Installation targets
- Field mappings
- Environment variable interpolation

**Key Types:**
- `Config` - Main configuration structure
- `Install` - Installation settings
- `Repo` - Repository settings

### 2. Resource Discovery (`pkg/discovery/`)

Finds resources in sources and categorizes them.

**Responsibilities:**
- Traverse directory structures
- Identify resource types (skill, command, agent, package)
- Parse frontmatter/metadata
- Handle multiple discovery patterns
- Support local and remote sources

**Key Types:**
- `Discoverer` - Main discovery engine
- `ResourceType` - Resource type enumeration
- `DiscoveredResource` - Resource metadata

### 3. Repository Management (`pkg/repository/`)

Manages the central resource repository.

**Responsibilities:**
- Track sources in `ai.repo.yaml`
- Cache repositories locally
- Sync sources
- Manage resource installation state
- Handle orphan cleanup

**Key Types:**
- `Repository` - Main repository interface
- `Source` - Source configuration
- `Manifest` - Parsed manifest structure

### 4. Installation (`pkg/installation/`)

Handles installing resources into projects.

**Responsibilities:**
- Create symlinks (local sources)
- Copy resources (remote sources)
- Manage tool-specific directories
- Track installed resources
- Handle multi-tool installation

**Key Types:**
- `Installer` - Installation engine
- `InstallationTarget` - Tool configuration
- `InstallationResult` - Operation result

### 5. Resource Types (`pkg/resource/`)

Defines different resource types and their formats.

**Supports:**
- Skills (SKILL.md)
- Commands (.md files)
- Agents (.md files)
- Packages (manifest-based)

**Key Types:**
- `Resource` - Base resource interface
- `Skill` - Skill resource
- `Command` - Command resource
- `Agent` - Agent resource
- `Package` - Package resource

### 6. Pattern Matching (`pkg/pattern/`)

Implements glob pattern matching for resources.

**Responsibilities:**
- Parse patterns (type/name)
- Compile patterns to matchers
- Match resources against patterns
- Support wildcards and ranges

**Key Functions:**
- `ParsePattern()` - Parse pattern string
- `CompilePattern()` - Create matcher
- `Match()` - Check if resource matches

### 7. Git Operations (`pkg/git/`)

Handles Git interactions for sources.

**Responsibilities:**
- Clone repositories
- Checkout specific refs
- Extract subpaths
- Cache management
- Credential handling

**Key Types:**
- `Repository` - Git repository operations
- `Cache` - Workspace cache management

### 8. Validation (`pkg/validation/`)

Validates resource formats and structure.

**Responsibilities:**
- Check resource frontmatter
- Validate required fields
- Ensure format compliance
- Report validation errors

**Key Types:**
- `Validator` - Main validator
- `ValidationError` - Error reporting

---

## Data Flow Diagrams

### Adding a Source

```
aimgr repo add gh:owner/repo
        ↓
Parse source URL
        ↓
Clone to workspace cache
        ↓
Discover resources
        ↓
Write to ai.repo.yaml
        ↓
Create symlinks/copy files
        ↓
Report results
```

### Installing a Resource

```
aimgr install skill/pdf-processing
        ↓
Parse pattern
        ↓
Find matching resources in repository
        ↓
For each target tool (claude, opencode, ...):
  - Create tool-specific directory
  - Create symlink to resource
  - Update ai.package.yaml
        ↓
Report installation summary
```

### Syncing Sources

```
aimgr repo sync
        ↓
Load ai.repo.yaml
        ↓
For each source:
  - Clone/pull from source
  - Discover resources
  - Compare with current state
  - Update symlinks/copies
  - Track changes
        ↓
Report sync results
```

---

## Key Design Principles

### 1. Single Responsibility

Each package has a clear, focused responsibility.

### 2. Interface-Based Design

Components use interfaces for flexibility and testability.

### 3. Immutability

Configuration and resource data structures are largely immutable after creation.

### 4. Error Handling

Errors are wrapped with context and propagated up the call stack.

### 5. Logging

Operations log progress through structured logging (suitable for CLI output).

---

## File Organization

### Repository Structure

```
~/.local/share/ai-config/repo/          # Default repository location
├── ai.repo.yaml                        # Source manifest
├── skills/                             # Skills directory
│   └── pdf-processing/
│       └── SKILL.md
├── commands/                           # Commands directory
│   └── my-command/
│       └── my-command.md
├── agents/                             # Agents directory
│   └── reviewer.md
├── packages/                           # Packages directory
└── .modifications/                     # Tool-specific variants (if mappings configured)
    ├── claude/
    ├── opencode/
    └── copilot/
```

### Project Structure

```
~/my-project/                          # Project directory
├── ai.package.yaml                    # Project resource manifest
├── .claude/                           # Claude Code resources
│   ├── skills/
│   ├── commands/
│   └── agents/
├── .opencode/                         # OpenCode resources
│   ├── skills/
│   ├── commands/
│   └── agents/
├── .github/
│   └── skills/                        # GitHub Copilot skills
└── .windsurf/
    └── skills/                        # Windsurf skills
```

---

## Configuration

### Global Configuration

```yaml
# ~/.config/aimgr/aimgr.yaml
install:
  targets: [claude, opencode]
repo:
  path: ~/.local/share/ai-config/repo
mappings:
  skill:
    model:
      sonnet-4.5:
        opencode: "langdock/claude-sonnet-4-5"
        claude: "claude-sonnet-4"
```

### Project Manifest

```yaml
# ~/my-project/ai.package.yaml
resources:
  - skill/pdf-processing
  - command/my-command
  - agent/code-reviewer
```

### Repository Manifest

```yaml
# ~/.local/share/ai-config/repo/ai.repo.yaml
version: 1
sources:
  - name: my-local-skills
    path: /home/user/dev/my-skills
  - name: community
    url: https://github.com/agentskills/catalog
    ref: v1.0.0
```

---

## Extension Points

### Adding a New Tool

To add support for a new AI tool:

1. Create handler in `pkg/installation/`
2. Add directory mapping (e.g., `.newTool/`)
3. Register in installation targets configuration
4. Add tests

### Adding Resource Type Support

To support a new resource type:

1. Create struct in `pkg/resource/`
2. Implement resource interface
3. Update discovery patterns in `pkg/discovery/`
4. Add validation in `pkg/validation/`
5. Update CLI commands

### Adding Patterns to Discovery

Customize resource discovery by:

1. Updating discovery patterns in config
2. Extending discovery package
3. Adding support for new directory structures

---

## Testing Strategy

### Unit Tests

Test individual components in isolation:

```bash
go test ./pkg/config
go test ./pkg/pattern
go test ./pkg/discovery
```

### Integration Tests

Test component interactions:

```bash
go test ./test/integration
```

### End-to-End Tests

Test complete workflows:

```bash
go test ./test/e2e
```

---

## Performance Considerations

### Workspace Caching

- Repositories are cloned once and cached
- Subsequent syncs use cached copies
- Cache location: `~/.cache/aimgr/workspace/`

### Resource Discovery

- Discovery results are cached during session
- Deep recursive search limited to 5 levels
- Parallel discovery for multiple sources

### Installation

- Symlink creation is faster than copying
- Local sources are symlinked (no copying)
- Remote sources are copied (stability)

---

## Security Considerations

### Authentication

- Git credentials handled by system Git
- No credential storage in aimgr
- SSH key support via SSH agent

### Permissions

- Repository directory permissions checked
- Symlink creation requires appropriate permissions
- Installation validates target directories

### Validation

- All resources validated before installation
- Frontmatter format checking
- Resource metadata validation

---

## See Also

- [[Code Style]] - Coding conventions
- [[Testing]] - Test guidelines
- [[Development Environment]] - Setup for development
- [GitHub Repository](https://github.com/dynatrace-oss/ai-config-manager) - Source code

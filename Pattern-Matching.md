# Pattern Matching

This document explains how to use glob patterns to filter and match resources in aimgr.

## Pattern Syntax

### Basic Wildcards

- `*` - Matches any sequence of characters (except `/`)
- `?` - Matches any single character
- `[abc]` - Matches any character in the set (a, b, or c)
- `[a-z]` - Matches any character in the range (a through z)
- `{a,b}` - Matches either a or b

### Type Prefix

Patterns can optionally include a resource type prefix:

- `type/pattern` - Matches only resources of the specified type
- `pattern` - Matches resources of any type

**Valid types**: `command`, `skill`, `agent`, `package`

---

## Pattern Examples

### Simple Patterns

**Match all resources:**
```bash
aimgr list "*"
```

**Match resources starting with "test":**
```bash
aimgr list "test*"
```

**Match resources ending with "helper":**
```bash
aimgr list "*helper"
```

**Match resources containing "web":**
```bash
aimgr list "*web*"
```

### Type-Specific Patterns

**Match all skills:**
```bash
aimgr list "skill/*"
```

**Match all packages:**
```bash
aimgr list "package/*"
```

**Match all agents:**
```bash
aimgr list "agent/*"
```

**Match all commands:**
```bash
aimgr list "command/*"
```

### Combined Patterns

**Match skills starting with "pdf":**
```bash
aimgr list "skill/pdf*"
```

**Match packages with "tools" in the name:**
```bash
aimgr list "package/*tools*"
```

**Match commands starting with "test" or "build":**
```bash
aimgr list "command/{test,build}*"
```

**Match skills with version suffix:**
```bash
aimgr list "skill/*-v?"
```

---

## CLI Usage

### List Command

List resources matching a pattern:

```bash
# List all skills
aimgr list skill/*

# List skills starting with "web"
aimgr list skill/web*

# List all resources containing "test"
aimgr list *test*
```

### Install Command

Install resources matching a pattern:

```bash
# Install all skills
aimgr install skill/*

# Install commands starting with "test"
aimgr install command/test*

# Install with multiple patterns
aimgr install "skill/pdf*" "agent/code*"
```

### Uninstall Command

Uninstall resources matching a pattern:

```bash
# Uninstall all agents
aimgr uninstall agent/*

# Uninstall skills ending with "helper"
aimgr uninstall skill/*helper
```

### Repository Commands

**Add with filter:**
```bash
# Add only skills from a repository
aimgr repo add gh:owner/repo --filter "skill/*"

# Add only packages
aimgr repo add local:~/resources/ --filter "package/*"

# Add resources matching pattern
aimgr repo add gh:owner/repo --filter "web-*"
```

**Remove with pattern:**
```bash
# Remove all test resources
aimgr repo remove "*test*"

# Remove all commands
aimgr repo remove command/*
```

---

## Shared Manifests

Patterns are used in shared `ai.repo.yaml` manifests via `sources[].include`:

```yaml
version: 1
sources:
  - name: community
    url: https://github.com/example/ai-tools
    include:
      - skill/*
      - command/release-*
```

**Semantics:** A resource is included if **any** pattern matches (OR logic).

After applying and syncing:

```bash
aimgr repo apply-manifest ./ai.repo.yaml
aimgr repo sync
```

---

## Advanced Usage

### Multiple Filters

Add multiple filters (all must match - AND logic):

```bash
# Add skills AND packages only
aimgr repo add gh:owner/repo --filter "skill/*" --filter "package/*"
```

### Dry Run Preview

See what matches without making changes:

```bash
aimgr list "skill/pdf*" --dry-run
aimgr repo add gh:owner/repo --filter "skill/*" --dry-run
```

### Output Formats

See matches in different formats:

```bash
# Table (default)
aimgr list "skill/*"

# JSON
aimgr list "skill/*" --format=json

# YAML
aimgr list "skill/*" --format=yaml
```

---

## Best Practices

### 1. Use Type Prefixes

```bash
# Clear and explicit
aimgr install "skill/pdf*"

# Less explicit
aimgr install "pdf*"
```

### 2. Quote Patterns with Special Characters

```bash
# Correct - quotes preserve special chars
aimgr install "skill/*"

# May fail without quotes
aimgr install skill/*
```

### 3. Test with List First

```bash
# Preview what will be installed
aimgr list "skill/web*"

# Then install
aimgr install "skill/web*"
```

### 4. Use Specific Patterns

```bash
# Specific - easier to verify
aimgr install "skill/pdf-processing" "command/test-*"

# Risky - matches too much
aimgr install "*"
```

---

## Troubleshooting

### Pattern Matches Nothing

**Problem:** Pattern matches no resources.

**Solution:**

```bash
# 1. Check available resources
aimgr list

# 2. Verify pattern syntax
aimgr list "skill/*"

# 3. Try simpler pattern
aimgr list "skill/p*"
```

### Pattern Matches Too Much

**Problem:** Pattern matches unintended resources.

**Solution:**

```bash
# 1. Be more specific
aimgr list "skill/pdf-*"  # Instead of "skill/*"

# 2. Use type prefix
aimgr list "skill/web*"   # Instead of "*web*"

# 3. Preview with --dry-run
aimgr install "pattern" --dry-run
```

### Quotes Not Working

**Problem:** Pattern not working as expected in shell.

**Solution:**

```bash
# Correct - single quotes prevent shell expansion
aimgr list 'skill/*'

# Also correct - double quotes
aimgr list "skill/*"

# Risky - no quotes, shell expands *
aimgr list skill/*
```

---

## See Also

- [[Getting Started]] - First steps with aimgr
- [[Sources]] - Managing resource sources
- [[Troubleshooting]] - Common issues and solutions

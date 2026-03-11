# Repairing Resources

This guide covers how to diagnose and fix issues with your aimgr installations and projects.

---

## Overview

The `aimgr repair` and `aimgr verify` commands help you:

- **Verify** - Check for installation issues without making changes (read-only)
- **Repair** - Fix broken symlinks and missing installations
- **Clean** - Remove unmanaged files and stale manifest entries

---

## Verify Command

The `verify` command is read-only and helps diagnose issues.

### Basic Usage

```bash
# Check current project
cd ~/my-project
aimgr verify
```

### What It Checks

- ✅ Installed resources are valid
- ✅ Symlinks point to existing resources
- ✅ All declared resources in `ai.package.yaml` are installed
- ✅ No broken symlinks
- ✅ Repository is accessible

### Output Example

```
Verification Results for /home/user/my-project

Installed Resources:
  ✓ skill/pdf-processing - Claude, OpenCode
  ✓ command/test - Claude
  ⚠ agent/reviewer - Missing (in package but not installed)

Issues Found:
  - 1 missing resource
  - 0 broken symlinks

Status: NEEDS REPAIR
```

---

## Repair Command

The `repair` command fixes issues found by `verify`.

### Basic Usage

```bash
cd ~/my-project
aimgr repair
```

By default, `repair`:
1. Fixes broken symlinks
2. Reinstalls missing resources
3. Prompts for confirmation before making changes

### Options

| Flag | Description |
|------|-------------|
| `--dry-run` | Preview changes without making them |
| `--reset` | Also remove unmanaged files |
| `--prune-package` | Also clean stale manifest entries |
| `--force` | Skip confirmation prompts |

---

## Common Repair Scenarios

### Scenario 1: Fix Broken Symlinks

**Problem:** A resource was deleted from the repository, but projects have broken symlinks.

**Solution:**

```bash
cd ~/project-with-broken-links
aimgr verify           # Shows broken symlinks
aimgr repair --dry-run # Preview fixes
aimgr repair           # Fix (prompts for confirmation)
```

**What happens:**
- Broken symlinks are detected
- Resources are reinstalled from repository (if available)
- Or symlinks are removed if resource no longer exists

### Scenario 2: Clean Up Unmanaged Files

**Problem:** Resource directories contain files not installed by aimgr (manual edits, stale files, etc.).

**Solution:**

```bash
cd ~/project
aimgr repair --reset --dry-run  # Preview what would be removed
aimgr repair --reset            # Remove unmanaged files
```

**What happens:**
- Unmanaged files are identified
- You're prompted for confirmation
- Files are removed after approval

### Scenario 3: Clean Stale Manifest Entries

**Problem:** `ai.package.yaml` declares resources that no longer exist in the repository.

**Solution:**

```bash
cd ~/project
aimgr repair --prune-package --dry-run  # Preview cleanup
aimgr repair --prune-package            # Clean entries
```

**What happens:**
- Stale entries are identified
- They're removed from `ai.package.yaml`
- Corresponding installed resources are uninstalled

### Scenario 4: Full Cleanup

**Problem:** Multiple issues - broken symlinks, unmanaged files, and stale entries.

**Solution:**

```bash
cd ~/project
# Preview all changes
aimgr repair --reset --prune-package --dry-run

# Perform full cleanup (non-interactive)
aimgr repair --reset --prune-package --force
```

**What happens:**
- All issues are fixed
- No prompts (force flag)
- Project is in clean state

---

## Repository Repair

Use `aimgr repo repair` to fix repository metadata issues.

### Basic Usage

```bash
aimgr repo repair           # Fix issues with prompts
aimgr repo repair --dry-run # Preview without changes
```

### What It Fixes

- Missing repository metadata
- Orphaned resource entries
- Inconsistent source tracking
- Corrupted manifests (when possible)

---

## Workflow Examples

### Example 1: Update After Moving Local Source

**Scenario:** You moved a local resource directory to a new location.

**Steps:**

```bash
# 1. Move the source
mv ~/old-resources ~/new-resources

# 2. Update ai.repo.yaml
vim ~/.local/share/ai-config/repo/ai.repo.yaml
# Change: path: /home/user/old-resources
# To: path: /home/user/new-resources

# 3. Verify projects
cd ~/project1
aimgr verify

# 4. Fix broken symlinks
aimgr repair
```

### Example 2: Clean Up After Repository Migration

**Scenario:** You migrated your repository to a new location.

**Steps:**

```bash
# 1. Copy repository to new location
cp -r ~/.local/share/ai-config/repo ~/my-new-repo

# 2. Update config
cat >> ~/.config/aimgr/aimgr.yaml << 'EOF'
repo:
  path: ~/my-new-repo
EOF

# 3. Verify all projects
cd ~/project1 && aimgr verify
cd ~/project2 && aimgr verify

# 4. Repair if needed
cd ~/project1 && aimgr repair
cd ~/project2 && aimgr repair

# 5. (Optional) Remove old repository
rm -rf ~/.local/share/ai-config/repo
```

### Example 3: Force Clean Install

**Scenario:** You want to completely reset a project's AI resources.

**Steps:**

```bash
cd ~/project
# 1. Uninstall everything
aimgr uninstall "*"

# 2. Clean up completely
aimgr repair --reset --prune-package --force

# 3. Reinstall from scratch
aimgr install skill/my-skill
```

### Example 4: Migrate Between Tools

**Scenario:** You're switching from Claude to OpenCode and want to reorganize.

**Steps:**

```bash
cd ~/project
# 1. Check current state
aimgr list

# 2. Update config to new tool
aimgr config set install.targets opencode

# 3. Reinstall for new tool
aimgr install "skill/*"

# 4. Remove old Claude files
aimgr repair --reset --force
```

---

## Understanding ai.package.yaml

The `ai.package.yaml` file tracks which resources your project depends on.

### Format

```yaml
# Project AI resource manifest
resources:
  - skill/pdf-processing
  - command/test
  - agent/code-reviewer
```

### When to Edit Manually

```bash
# Add resource declaration
echo "  - skill/new-skill" >> ai.package.yaml

# Then install it
aimgr install skill/new-skill
```

### Stale Entries

Stale entries occur when:
1. Resource is removed from repository
2. But `ai.package.yaml` still references it

**Clean them up:**
```bash
aimgr repair --prune-package
```

---

## Understanding Symlinks

aimgr uses symbolic links to install resources. Understanding symlinks helps with troubleshooting.

### How They Work

```bash
# Original file in repository
~/.local/share/ai-config/repo/skills/pdf-processing/SKILL.md

# Symlink in project
~/.my-project/.claude/skills/pdf-processing/SKILL.md -> (points to original)
```

### Broken Symlinks

A symlink becomes "broken" when:
1. The original file is deleted
2. The original directory is moved
3. Permissions change

**Detect:**
```bash
ls -l ~/.my-project/.claude/skills/pdf-processing/SKILL.md
# Output shows: SKILL.md -> /path/that/no/longer/exists
```

**Fix:**
```bash
aimgr repair  # Reinstalls or removes
```

---

## Troubleshooting Repair Issues

### Repair won't run without confirmation

**Solution:** Use `--force`:
```bash
aimgr repair --force
```

### Repair deleted files I wanted to keep

**Problem:** You used `--reset` and lost files.

**Solution:**

```bash
# 1. Check git history if available
git diff

# 2. Reinstall resources
aimgr install skill/my-skill

# 3. Re-add unmanaged files if needed
```

### Repository repair fails

**Problem:** `aimgr repo repair` reports errors it can't fix.

**Solution:**

```bash
# 1. Backup current state
cp -r ~/.local/share/ai-config/repo ~/.local/share/ai-config/repo.backup

# 2. Try manual fix or rebuild
aimgr repo sync

# 3. If still broken, restore backup
rm -rf ~/.local/share/ai-config/repo
mv ~/.local/share/ai-config/repo.backup ~/.local/share/ai-config/repo
```

---

## Best Practices

### 1. Always Use --dry-run First

```bash
# Preview before making changes
aimgr repair --reset --dry-run

# Then execute if it looks good
aimgr repair --reset --force
```

### 2. Back Up Before Major Operations

```bash
# Backup project
cp -r ~/my-project ~/my-project.backup

# Or use git
cd ~/my-project && git commit -m "Before repair"
```

### 3. Regular Verification

```bash
# Check health periodically
cd ~/my-project
aimgr verify
```

### 4. Test in Development First

```bash
# Test repair operations in a development project
cd ~/dev-project
aimgr repair --reset --dry-run

# Only apply to production after verifying
cd ~/production-project
aimgr repair --reset
```

### 5. Use Version Control

```bash
# Track ai.package.yaml in git
cd ~/my-project
git add ai.package.yaml
git commit -m "Track resource dependencies"
```

---

## See Also

- [[Getting Started]] - First steps
- [[Configuration]] - Config options
- [[Sources]] - Managing sources
- [[Troubleshooting]] - Common issues

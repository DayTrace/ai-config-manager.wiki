# Troubleshooting

Common issues and solutions when using aimgr.

---

## Installation Issues

### Command not found after installation

**Problem:** Running `aimgr` returns "command not found".

**Solution:** Ensure aimgr is in your PATH:
```bash
# Check if /usr/local/bin is in PATH
echo $PATH

# Add to PATH if needed (add to ~/.bashrc or ~/.zshrc)
export PATH="/usr/local/bin:$PATH"
```

---

## Resource Visibility Issues

### Resources not showing in my AI tool

**Problem:** Installed resources don't appear in Claude Code, OpenCode, etc.

**Solutions:**
1. Check that resources are installed: `aimgr list`
   - Look at the **TARGETS** column to see which tools have the resource
   - If your tool isn't listed, the resource isn't installed for that tool
2. Verify your tool is using the right directory (`.claude/`, `.opencode/`, etc.)
3. Check installation targets: `aimgr config get install.targets`
4. Restart your AI tool to pick up new resources

---

## Sync Status Issues

### Resource marked with * (not in manifest)

**What it means:** The resource is installed but not declared in your `ai.package.yaml` file.

**Solutions:**
- To track as a project dependency, add it to `ai.package.yaml`:
  ```yaml
  resources:
    - skill/my-skill
    - command/my-command
  ```
- If it's temporary, you can ignore the `*` symbol

### Resource marked with warning (not installed)

**What it means:** The resource is declared in `ai.package.yaml` but not installed.

**Solution:**
```bash
# Install the specific resource
aimgr install skill/my-skill

# Or install all missing
aimgr repair
```

---

## Configuration Issues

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

Check precedence:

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

Ensure write permissions:

```bash
# Check permissions
ls -ld ~/my-repo

# Fix permissions
chmod 755 ~/my-repo
```

---

## Source Management Issues

### Source not showing in repo info

**What it means:** The source was not successfully added to `ai.repo.yaml`.

**Solutions:**
1. Check if `ai.repo.yaml` exists:
   ```bash
   aimgr repo info
   ```
2. If missing, initialize:
   ```bash
   aimgr repo init
   ```
3. Re-add your sources:
   ```bash
   aimgr repo add local:~/my-resources/
   ```

### Source Not Found After Moving

**Problem:** Local source was moved to a new location.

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
aimgr repo sync  # Other sources continue

# If permanently unavailable
aimgr repo drop-source company-resources --keep-resources
```

### Authentication Failed

**Problem:** Cannot access private repository.

**Solution:**

```bash
# For HTTPS - configure credential helper
git config --global credential.helper store

# For SSH - ensure keys configured
ssh -T git@github.com
```

---

## Common Errors

### "Resource already exists" error

**Problem:** Adding or installing a resource fails because it already exists.

**Solution:** Use `--force` to overwrite:
```bash
aimgr repo add local:~/resource/ --force
aimgr install skill/foo --force
```

### Broken symlinks after removing resource

**Problem:** After removing a resource from the repository, projects have broken symlinks.

**Solution:** Use `aimgr repair` to fix:
```bash
cd ~/project1
aimgr repair    # Fixes broken symlinks
```

Or uninstall cleanly before removing:
```bash
# 1. Uninstall from all projects
cd ~/project1 && aimgr uninstall skill/foo
cd ~/project2 && aimgr uninstall skill/foo

# 2. Then remove from repository
aimgr repo remove skill foo
```

### Stale entries in ai.package.yaml

**Problem:** `ai.package.yaml` references resources that no longer exist.

**Solution:**
```bash
# Preview what would be removed
aimgr repair --prune-package --dry-run

# Remove invalid references
aimgr repair --prune-package --force
```

### Unmanaged files in resource directories

**Problem:** Resource directories contain files not installed by aimgr.

**Solution:**
```bash
# Preview what would be removed
aimgr repair --reset --dry-run

# Remove unmanaged files
aimgr repair --reset --force
```

### Repository metadata issues

**Problem:** Repository has missing or corrupted metadata.

**Solution:**
```bash
# Fix missing/orphaned metadata
aimgr repo repair

# Preview before fixing
aimgr repo repair --dry-run
```

---

## Sync and Update Issues

### Resources not updating after sync

**Problem:** Repository resources not showing latest changes.

**Solution:**
```bash
# Sync all sources
aimgr repo sync

# Force re-import
aimgr repo sync --force
```

### Sync fails on one source

**Problem:** One source fails but others succeed.

**Solution:**

The sync continues with other sources:

```bash
# Check error message for which source failed
aimgr repo sync

# Fix that specific source
aimgr repo drop-source failing-source --keep-resources
aimgr repo add <corrected-source> --name=failing-source
```

---

## Pattern Matching Issues

### Pattern matches nothing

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

### Pattern matches too much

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

---

## Performance Issues

### Slow sync operations

**Problem:** `aimgr repo sync` taking a long time.

**Causes:**
- Large remote repositories
- Network latency
- Many sources

**Solutions:**

```bash
# Skip existing to avoid re-processing
aimgr repo sync --skip-existing

# Remove unnecessary sources
aimgr repo drop-source old-source

# Use filters to import selectively
aimgr repo drop-source source --keep-resources
aimgr repo add <source> --filter "skill/*"
```

### Clearing cache

The workspace cache is located at `~/.cache/aimgr/workspace/`. It's safe to clear:

```bash
rm -rf ~/.cache/aimgr/workspace/
aimgr repo sync  # Will re-download
```

---

## Windows-Specific Issues

### Symlinks not working on Windows

**Problem:** Windows requires special permissions for symlinks.

**Solutions:**

```bash
# Option 1: Enable Developer Mode
# Settings > Update & Security > For Developers > Developer Mode

# Option 2: Use remote source instead (copy mode)
# Push local to Git, then add as URL
aimgr repo drop-source my-source --keep-resources
aimgr repo add https://github.com/myuser/my-resources --force
```

---

## Getting More Help

### Enable Debug Output

Some commands support verbose output:

```bash
# Verbose output for more details
aimgr --verbose <command>
```

### Check Help for Each Command

```bash
# General help
aimgr --help

# Command-specific help
aimgr repo --help
aimgr install --help
aimgr config --help
```

### Look at Existing Resources

Check what's already working:

```bash
# List all resources
aimgr list --format=json

# Check specific resource
aimgr list "skill/example" --format=json
```

---

## Still Having Issues?

- **GitHub Issues**: [Report bugs](https://github.com/dynatrace-oss/ai-config-manager/issues)
- **GitHub Discussions**: [Ask questions](https://github.com/dynatrace-oss/ai-config-manager/discussions)
- **Documentation**: Check other wiki pages for detailed guides

---

## See Also

- [[Getting Started]] - First steps
- [[Configuration]] - Config options
- [[Sources]] - Source management
- [[Pattern Matching]] - Pattern syntax

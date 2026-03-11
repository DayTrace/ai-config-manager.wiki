# Output Formats

This document describes the different output formats supported by aimgr for scripting and automation.

---

## Overview

Most aimgr commands support multiple output formats:

- **Table** (default) - Human-readable table format
- **JSON** - Machine-readable JSON for scripting
- **YAML** - Machine-readable YAML for configuration

Use the `--format` flag to change output format:

```bash
aimgr list                      # Table (default)
aimgr list --format=json        # JSON
aimgr list --format=yaml        # YAML
```

---

## Table Format

The default human-readable format.

### Example: `aimgr list`

```
TYPE     NAME                  INSTALLED   TARGETS
skill    pdf-processing        ✓           claude, opencode
skill    web-scraper           ✗           -
command  test-runner           ✓           claude
agent    code-reviewer         ✓           opencode
package  web-dev-tools         ✗           -
```

### Symbols

| Symbol | Meaning |
|--------|---------|
| ✓ | Resource is installed |
| ✗ | Resource is not installed |
| ⚠ | Warning or issue |
| * | Modified or tracked in manifest |
| - | No targets or not applicable |

---

## JSON Format

Machine-readable JSON for scripting and automation.

### `aimgr list --format=json`

```json
{
  "resources": [
    {
      "name": "pdf-processing",
      "type": "skill",
      "installed": true,
      "targets": ["claude", "opencode"],
      "description": "PDF processing and analysis skill"
    },
    {
      "name": "web-scraper",
      "type": "skill",
      "installed": false,
      "targets": [],
      "description": "Web scraping and data extraction"
    }
  ],
  "total": 2
}
```

### `aimgr repo info --format=json`

```json
{
  "repository_path": "/home/user/.local/share/ai-config/repo",
  "resources": {
    "skills": 12,
    "commands": 5,
    "agents": 3,
    "packages": 2,
    "total": 22
  },
  "sources": [
    {
      "name": "personal-skills",
      "type": "local",
      "path": "/home/user/dev/my-skills",
      "last_synced": "2026-03-11T14:30:00Z"
    },
    {
      "name": "community",
      "type": "remote",
      "url": "https://github.com/agentskills/catalog",
      "ref": "v1.2.0",
      "last_synced": "2026-03-11T14:25:00Z"
    }
  ]
}
```

### `aimgr repo list --format=json`

```json
{
  "resources": [
    {
      "id": "skill/pdf-processing",
      "type": "skill",
      "name": "pdf-processing",
      "description": "PDF processing capability",
      "source": "community",
      "sync_status": "in-sync"
    }
  ]
}
```

---

## YAML Format

Alternative human-friendly machine-readable format.

### `aimgr list --format=yaml`

```yaml
resources:
  - name: pdf-processing
    type: skill
    installed: true
    targets:
      - claude
      - opencode
    description: PDF processing and analysis skill
  - name: web-scraper
    type: skill
    installed: false
    targets: []
    description: Web scraping and data extraction
total: 2
```

### `aimgr repo info --format=yaml`

```yaml
repository_path: /home/user/.local/share/ai-config/repo
resources:
  skills: 12
  commands: 5
  agents: 3
  packages: 2
  total: 22
sources:
  - name: personal-skills
    type: local
    path: /home/user/dev/my-skills
    last_synced: '2026-03-11T14:30:00Z'
  - name: community
    type: remote
    url: https://github.com/agentskills/catalog
    ref: v1.2.0
    last_synced: '2026-03-11T14:25:00Z'
```

---

## Scripting Examples

### Bash Scripts

#### List all installed skills

```bash
#!/bin/bash
aimgr list --format=json | jq '.resources[] | select(.type == "skill" and .installed == true)'
```

#### Find resources by pattern

```bash
#!/bin/bash
PATTERN="$1"
aimgr list --format=json | jq ".resources[] | select(.name | test(\"$PATTERN\"))"
```

#### Count resources by type

```bash
#!/bin/bash
aimgr list --format=json | jq 'group_by(.type) | map({type: .[0].type, count: length})'
```

#### Install specific resources

```bash
#!/bin/bash
aimgr list --format=json | jq -r '.resources[] | select(.type == "skill") | .name' | while read skill; do
  aimgr install "skill/$skill"
done
```

### Python Scripts

#### Check resource installation status

```python
#!/usr/bin/env python3
import json
import subprocess

result = subprocess.run(['aimgr', 'list', '--format=json'], 
                       capture_output=True, text=True)
data = json.loads(result.stdout)

for resource in data['resources']:
    status = "✓" if resource['installed'] else "✗"
    print(f"{status} {resource['type']}/{resource['name']}")
```

#### Filter and install resources

```python
#!/usr/bin/env python3
import json
import subprocess

# Get list
result = subprocess.run(['aimgr', 'list', '--format=json'],
                       capture_output=True, text=True)
data = json.loads(result.stdout)

# Filter and install
for resource in data['resources']:
    if 'web' in resource['name'] and resource['type'] == 'skill':
        print(f"Installing {resource['name']}...")
        subprocess.run(['aimgr', 'install', f"skill/{resource['name']}"])
```

### Jq Queries

Extract useful information with `jq`:

```bash
# Get all installed resources
aimgr list --format=json | jq '.resources[] | select(.installed == true)'

# Get uninstalled resources
aimgr list --format=json | jq '.resources[] | select(.installed == false)'

# Count by type
aimgr list --format=json | jq 'group_by(.type) | map({type: .[0].type, count: length})'

# Get resources for specific tool
aimgr list --format=json | jq '.resources[] | select(.targets[] == "claude")'

# Extract names of skills
aimgr list --format=json | jq '.resources[] | select(.type == "skill") | .name'

# Create CSV output
aimgr list --format=json | jq -r '.resources[] | [.type, .name, .installed] | @csv'
```

---

## CI/CD Integration

### GitHub Actions

```yaml
name: Verify Resources

on: [push]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Install aimgr
        run: go install github.com/dynatrace-oss/ai-config-manager/v3/cmd/aimgr@latest
      - name: Check resources
        run: |
          aimgr list --format=json > resources.json
          
          # Check that we have at least some resources
          COUNT=$(jq '.total' resources.json)
          if [ "$COUNT" -eq 0 ]; then
            echo "Error: No resources found"
            exit 1
          fi
          
          # Check for broken symlinks
          BROKEN=$(jq '.resources[] | select(.installed == true and .targets | length == 0)' resources.json | wc -l)
          if [ "$BROKEN" -gt 0 ]; then
            echo "Warning: $BROKEN broken resources"
          fi
```

### GitLab CI

```yaml
check_resources:
  stage: test
  script:
    - aimgr list --format=json > resources.json
    - |
      COUNT=$(jq '.total' resources.json)
      if [ "$COUNT" -eq 0 ]; then
        echo "No resources found"
        exit 1
      fi
  artifacts:
    reports:
      dotenv: resources.json
```

---

## Output Field Reference

### Resource Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Resource name |
| `type` | string | Resource type (skill, command, agent, package) |
| `installed` | boolean | Whether resource is installed |
| `targets` | array | AI tools with resource installed |
| `description` | string | Resource description |
| `source` | string | Source this resource came from |
| `sync_status` | string | Sync status (in-sync, modified, not-installed) |

### Repository Fields

| Field | Type | Description |
|-------|------|-------------|
| `repository_path` | string | Path to repository |
| `total` | integer | Total number of resources |
| `resources` | object | Resource counts by type |
| `sources` | array | Configured sources |

### Source Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Source name |
| `type` | string | Source type (local, remote) |
| `path` | string | Path to local source (if local) |
| `url` | string | URL to remote source (if remote) |
| `ref` | string | Git ref (branch/tag/commit) |
| `last_synced` | string | Last sync timestamp (ISO 8601) |

---

## Tips and Tricks

### Pretty Print JSON

```bash
aimgr list --format=json | jq .
```

### Convert Between Formats

```bash
# JSON to YAML
aimgr list --format=json | jq -r 'to_entries' | yq eval -P -

# YAML to JSON
aimgr list --format=yaml | yq eval -o json -
```

### Filter by Multiple Criteria

```bash
# Get installed skills for Claude
aimgr list --format=json | jq '.resources[] | select(.type == "skill" and .installed == true and (.targets[] == "claude"))'

# Get uninstalled commands
aimgr list --format=json | jq '.resources[] | select(.type == "command" and .installed == false)'
```

### Generate Reports

```bash
# Generate installation report
aimgr list --format=json | jq '{
  date: now | todate,
  total_resources: .total,
  installed: [.resources[] | select(.installed == true)] | length,
  resources_by_type: group_by(.type) | map({type: .[0].type, count: length})
}'
```

---

## Error Output

Errors are printed to stderr and exit with non-zero status:

```bash
$ aimgr install nonexistent
Error: resource 'nonexistent' not found

$ echo $?
1
```

For JSON mode, errors are reported as:

```json
{
  "error": "resource 'nonexistent' not found",
  "code": "NOT_FOUND"
}
```

---

## See Also

- [[Getting Started]] - First steps
- [[Pattern Matching]] - Filter patterns
- [[Troubleshooting]] - Common issues

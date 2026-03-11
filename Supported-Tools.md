# Supported AI Tools

This page documents the AI tools supported by aimgr and their capabilities.

---

## Tool Compatibility Matrix

| Tool | Commands | Skills | Agents | Directory | Format |
|------|----------|--------|--------|-----------|--------|
| **Claude Code** | ✅ | ✅ | ✅ | `.claude/` | Native |
| **OpenCode** | ✅ | ✅ | ✅ | `.opencode/` | Native |
| **GitHub Copilot / VSCode** | ❌ | ✅ | ❌ | `.github/skills/` | AgentSkills |
| **Windsurf** | ❌ | ✅ | ❌ | `.windsurf/skills/` | AgentSkills |

---

## Claude Code

### Overview

Claude Code is Anthropic's official AI IDE extension.

- **Website**: https://code.claude.com/
- **Directory**: `.claude/`
- **Supported Resources**: Commands, Skills, Agents

### Installation

```bash
# Configure for Claude
aimgr config set install.targets claude

# Install resources
cd ~/my-project
aimgr install skill/pdf-processing
```

### Resource Formats

#### Skills (SKILL.md)

```markdown
---
name: My Skill
description: What this skill does
type: skill
tools:
  - name: "Analyze PDF"
    description: "Analyze PDF files"
---

Your skill implementation here
```

#### Commands

```markdown
---
name: my-command
description: What this command does
type: command
---

Command implementation
```

#### Agents

```markdown
---
name: code-reviewer
type: agent
description: Performs code reviews
---

Agent system prompt and behavior
```

### Documentation

- [Claude Code Documentation](https://claude.ai/docs/claude-code)
- [AgentSkills Format](https://agentskills.io/)

---

## OpenCode

### Overview

OpenCode is an open-source AI coding assistant.

- **Website**: https://opencode.ai/
- **Directory**: `.opencode/`
- **Supported Resources**: Commands, Skills, Agents

### Installation

```bash
# Configure for OpenCode
aimgr config set install.targets opencode

# Install resources
cd ~/my-project
aimgr install skill/pdf-processing
```

### Resource Formats

Same formats as Claude Code. OpenCode supports full compatibility with:
- Commands
- Skills
- Agents

### Special Considerations

**Model Names:** OpenCode uses provider-qualified model names:

```yaml
# In aimgr.yaml - map models to OpenCode format
mappings:
  skill:
    model:
      sonnet-4.5:
        opencode: "langdock/claude-sonnet-4-5"
        claude: "claude-sonnet-4"
```

### Documentation

- [OpenCode Documentation](https://opencode.ai/docs)
- [AgentSkills Format](https://agentskills.io/)

---

## GitHub Copilot / VSCode

### Overview

GitHub Copilot integrates with Visual Studio Code for AI-powered code completion.

- **Website**: https://github.com/features/copilot
- **Directory**: `.github/skills/`
- **Supported Resources**: Skills only (AgentSkills format)

### Important Limitations

- ❌ Commands not supported
- ❌ Agents not supported
- ✅ Skills only (AgentSkills format)

### Installation

```bash
# Configure for GitHub Copilot
aimgr config set install.targets copilot

# Or use vscode (both work)
aimgr config set install.targets vscode

# Install skills
cd ~/my-project
aimgr install skill/pdf-processing
```

### Resource Format

Skills use the AgentSkills format (SKILL.md):

```markdown
---
name: My Skill
type: skill
description: What this skill does
---

Skill implementation
```

Commands and Agents cannot be installed for GitHub Copilot.

### Documentation

- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [VSCode Documentation](https://code.visualstudio.com/)
- [AgentSkills Format](https://agentskills.io/)

---

## Windsurf

### Overview

Windsurf is a code generation tool by Codeium.

- **Website**: https://codeium.com/windsurf
- **Directory**: `.windsurf/skills/`
- **Supported Resources**: Skills only (AgentSkills format)

### Important Limitations

- ❌ Commands not supported
- ❌ Agents not supported
- ✅ Skills only (AgentSkills format)

### Installation

```bash
# Configure for Windsurf
aimgr config set install.targets windsurf

# Install skills
cd ~/my-project
aimgr install skill/pdf-processing
```

### Resource Format

Skills use the AgentSkills format (SKILL.md):

```markdown
---
name: My Skill
type: skill
description: What this skill does
---

Skill implementation
```

Commands and Agents cannot be installed for Windsurf.

### Documentation

- [Windsurf Documentation](https://codeium.com/windsurf)
- [Codeium Documentation](https://codeium.com/)
- [AgentSkills Format](https://agentskills.io/)

---

## Multi-Tool Installation

### Configure Multiple Tools

```bash
# Install for multiple tools
aimgr config set install.targets claude,opencode

# Or set individually
aimgr config set install.targets claude
aimgr config set install.targets opencode
```

### How It Works

1. You install a resource once
2. aimgr creates symlinks in `.claude/`, `.opencode/`, `.github/skills/`, etc.
3. Each tool finds its resources in its own directory

### Example

```bash
# Configure for two tools
aimgr config set install.targets claude,opencode

# Install skill
cd ~/my-project
aimgr install skill/pdf-processing

# Result:
# .claude/skills/pdf-processing/SKILL.md -> symlink
# .opencode/skills/pdf-processing/SKILL.md -> symlink
```

---

## Resource Format Compatibility

### AgentSkills Format

The standard format used across AI tools:

```markdown
---
name: resource-name
type: skill|command|agent
description: "Human-readable description"
model: "model-name"
---

# Resource Implementation

Your code, instructions, or implementation here
```

**Supported by:**
- Claude Code (full support)
- OpenCode (full support)
- GitHub Copilot (skills only)
- Windsurf (skills only)

### Creating Your Own Resources

```bash
# Create a skill
mkdir my-skill
cat > my-skill/SKILL.md << 'EOF'
---
name: my-skill
type: skill
description: "Does something useful"
---

Implementation here
EOF

# Add to repository
aimgr repo add local:./my-skill
```

---

## Troubleshooting Tool-Specific Issues

### Resources not showing in tool

1. Check installation targets:
   ```bash
   aimgr config get install.targets
   ```

2. Verify resource is installed:
   ```bash
   aimgr list
   ```

3. Restart your AI tool

4. Check tool's resource directory:
   ```bash
   ls ~/.claude/skills/
   ls ~/.opencode/skills/
   ls ~/.github/skills/
   ls ~/.windsurf/skills/
   ```

### Tool-specific configuration

Each tool may have its own configuration requirements. Check the official documentation:

- **Claude Code**: https://code.claude.com/docs
- **OpenCode**: https://opencode.ai/docs
- **GitHub Copilot**: https://docs.github.com/en/copilot
- **Windsurf**: https://codeium.com/windsurf

---

## AgentSkills.io

### Overview

AgentSkills.io is the community standard format for AI agent skills:

- **Website**: https://agentskills.io/
- **Format**: SKILL.md with YAML frontmatter
- **Community**: Growing library of shared skills

### Why AgentSkills?

✅ Standard format across tools  
✅ Community-driven specification  
✅ Tool-agnostic resources  
✅ Easy sharing and discovery  

### Creating AgentSkills-Compatible Resources

```markdown
---
name: pdf-analyzer
type: skill
description: "Analyzes PDF files and extracts key information"
---

## Overview

This skill adds PDF analysis capabilities to your AI assistant.

## Usage

The skill automatically processes PDF files and:
1. Extracts text content
2. Identifies key sections
3. Summarizes findings
```

### Publishing Your Skills

1. Create your skill with proper SKILL.md format
2. Add to your repository
3. Share on AgentSkills.io or GitHub
4. Others can import with: `aimgr repo add gh:your-org/skills`

---

## See Also

- [[Getting Started]] - First steps with aimgr
- [[Configuration]] - Configure tools
- [[Sources]] - Add resources to your repository
- [AgentSkills.io](https://agentskills.io/) - Community skill format

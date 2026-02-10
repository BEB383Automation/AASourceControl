# Claude Code Learning Guide

A hands-on guide to mastering Claude Code, personalized for your AASourceControl project.

---

## Module 1: Getting Started

### What is Claude Code?
Claude Code is Anthropic's agentic coding CLI. It reads your codebase, edits files, runs commands, manages git, and connects to external tools — all through natural language conversation.

### Your First Session
When you run `claude` in your project directory, Claude Code:
1. Reads your `CLAUDE.md` file for project context
2. Scans your codebase structure
3. Waits for your instructions

**Try it:** Open a terminal in this project and type:
```bash
claude
```

### Understanding the Interface
- **Prompt area**: Type natural language requests
- **Tool calls**: Claude shows what actions it's taking (reading files, running commands)
- **Permission prompts**: Claude asks before running potentially impactful commands
- **Status line**: Shows model, token usage, and current mode

---

## Module 2: Core Concepts

### 2.1 Reading and Understanding Code

Claude Code can read any file in your project. Try these prompts:

```
What does SourceControl.ps1 do?
```

```
Explain the project structure
```

```
Are there any bugs in SourceControl.ps1?
```

> **Tip for your project:** Your `SourceControl.ps1` has a bug — it uses `Write-Out` instead of `Write-Output`. Ask Claude to find and fix it!

### 2.2 Editing Files

Claude Code makes targeted edits to files. It shows you exactly what changed.

```
Fix the Write-Out typo in SourceControl.ps1 to use Write-Output
```

```
Add a function to SourceControl.ps1 that lists all git branches
```

### 2.3 Running Commands

Claude can execute shell commands on your behalf:

```
Run git status and tell me what branch I'm on
```

```
Show me the git log for this project
```

### 2.4 Permission Modes

Claude Code has three permission modes:

| Mode | What it does |
|------|-------------|
| **Suggest** | Shows proposed changes, asks before each action |
| **Auto-accept** | Runs allowed tools automatically, still asks for others |
| **Plan** | Read-only — explores and plans without making changes |

Toggle with `Shift+Tab` during a session.

---

## Module 3: Slash Commands

Slash commands are built-in shortcuts. Type `/` to see them all.

### Essential Commands

| Command | When to Use |
|---------|-------------|
| `/init` | First time setting up a project — generates a CLAUDE.md |
| `/clear` | Between unrelated tasks to reset context |
| `/compact` | When conversation gets long — summarizes to save tokens |
| `/plan` | Before making big changes — think first, code second |
| `/help` | When you're stuck |
| `/cost` | Check how many tokens you've used |
| `/model` | Switch between models or adjust effort level |

### Practice Exercise

1. Start a Claude Code session
2. Type `/cost` to see token usage
3. Ask Claude a question about your code
4. Type `/compact` to summarize the conversation
5. Type `/clear` to start fresh

---

## Module 4: CLAUDE.md — Your Project's Memory

### What is CLAUDE.md?
A markdown file that gives Claude persistent context about your project. Claude reads it at the start of every session.

### What to Include
- Build/test/lint commands
- Code conventions and style rules
- Architecture overview
- Things Claude can't infer from code alone

### What NOT to Include
- Obvious things (language, framework — Claude can see your code)
- Lengthy documentation (keep it concise)
- Information that changes frequently

### Locations (in priority order)
1. `.claude/CLAUDE.md` — project-level (shared with team)
2. `CLAUDE.md` — project root (shared with team)
3. `~/.claude/CLAUDE.md` — global (applies to all your projects)

**Try it:** Open the `CLAUDE.md` in this project and customize it for your workflow.

---

## Module 5: Git Workflows

Claude Code has deep git integration. Here are common workflows:

### Creating Commits
```
Commit my changes with a descriptive message
```

### Reviewing Changes
```
What files have I changed? Summarize the diff.
```

### Creating Pull Requests
```
Create a PR with a detailed description of my changes
```

### Branch Management
```
Create a new branch called feature/add-logging
```

### Practice with Your Project
Your project has a simple history (2 commits). Try:
```
Show me the full git history of this project and explain each commit
```

---

## Module 6: MCP Servers — Connecting External Tools

### What is MCP?
Model Context Protocol lets Claude Code connect to external services like GitHub, databases, Slack, Jira, and more.

### Adding an MCP Server
```bash
# HTTP-based remote server (most common)
claude mcp add --transport http github https://api.githubcopilot.com/mcp/

# Local tool running on your machine
claude mcp add --transport stdio my-tool -- npx -y my-tool-package
```

### Managing MCP Servers
```bash
claude mcp list          # See configured servers
claude mcp remove NAME   # Remove a server
```

### In a Session
Type `/mcp` to check server status and authenticate.

### Useful MCP Servers to Try
- **GitHub**: PR reviews, issue management
- **Sentry**: Error monitoring
- **PostgreSQL**: Query databases directly
- **Notion**: Access documentation

---

## Module 7: Hooks — Automating Workflows

### What are Hooks?
Shell commands that run automatically at specific points in Claude Code's lifecycle. Unlike CLAUDE.md (which is advisory), hooks are deterministic.

### Hook Events

| Event | When it Fires |
|-------|--------------|
| `SessionStart` | Session begins |
| `PreToolUse` | Before Claude runs a tool |
| `PostToolUse` | After a tool succeeds |
| `Stop` | Claude finishes responding |
| `Notification` | Claude needs your attention |

### Example: Auto-format After Edits

Create `.claude/settings.json`:
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'File was edited!'"
          }
        ]
      }
    ]
  }
}
```

### Example: Inject Context at Session Start
```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Welcome to AASourceControl! Current branch:' && git branch --show-current"
          }
        ]
      }
    ]
  }
}
```

---

## Module 8: Custom Skills and Agents

### Skills (Custom Slash Commands)

Create reusable workflows in `.claude/skills/`:

**Example:** `.claude/skills/ps-review.md`
```markdown
---
name: ps-review
description: Review PowerShell scripts for best practices
---

Review the specified PowerShell script for:
1. Correct cmdlet usage (e.g., Write-Output not Write-Out)
2. Error handling with try/catch
3. Parameter declarations
4. Comment-based help blocks
5. Pipeline-friendly design
```

Invoke with: `/ps-review`

### Custom Agents (Subagents)

Define specialized agents in `.claude/agents/`:

**Example:** `.claude/agents/code-reviewer.md`
```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Grep, Glob
---

Analyze the code for:
- Logic errors
- Missing error handling
- Security issues
- Performance concerns

Provide a summary with severity ratings.
```

---

## Module 9: Advanced Techniques

### 9.1 Plan Mode Workflow
The most effective workflow for complex tasks:

1. **Explore** (Plan Mode): `claude --permission-mode plan`
   - Ask questions, read code, understand the problem
2. **Plan** (Plan Mode): Request an implementation plan
3. **Implement** (Normal Mode): Execute the plan
4. **Verify**: Run tests, check the result

### 9.2 Context Management
- `/clear` between unrelated tasks
- `/compact [focus area]` when context gets large
- Use subagents for investigation to keep main context clean
- Press `Esc` to stop and redirect Claude mid-action

### 9.3 Parallel Sessions with Git Worktrees
```bash
# Work on feature A in one terminal
git worktree add ../feature-a -b feature-a
cd ../feature-a && claude

# Work on feature B in another terminal
git worktree add ../feature-b -b feature-b
cd ../feature-b && claude
```

### 9.4 Headless Mode for Automation
```bash
# One-off query
claude -p "Explain this project"

# JSON output for scripts
claude -p "List all functions" --output-format json

# CI/CD integration
claude -p "Fix lint errors" --dangerously-skip-permissions
```

### 9.5 IDE Integration
- **VS Code**: Install "Claude Code" extension for inline diffs and @-mentions
- **JetBrains**: Plugin available in marketplace
- **Desktop App**: Download from claude.ai/desktop for visual session management

---

## Module 10: Putting It All Together

### Recommended Daily Workflow

1. **Start session**: `cd your-project && claude`
2. **Orient**: Ask Claude about recent changes or current state
3. **Plan**: Use `/plan` before complex changes
4. **Implement**: Work through tasks with Claude
5. **Verify**: Run tests, review diffs
6. **Commit**: Let Claude create descriptive commits
7. **Clean up**: `/clear` between tasks, `/compact` when needed

### Your Learning Path

- [ ] **Beginner**: Complete exercises 1-5 in `exercises.md`
- [ ] **Intermediate**: Set up MCP servers and hooks
- [ ] **Advanced**: Create custom skills and agents for your workflow
- [ ] **Expert**: Integrate Claude Code into CI/CD and automate reviews

---

## Quick Links

- [Exercises](exercises.md) — Hands-on practice
- [Cheat Sheet](cheat-sheet.md) — Quick reference
- [CLAUDE.md](CLAUDE.md) — Project configuration
- `.claude/` — Configuration directory with examples

# Claude Code Cheat Sheet

Quick reference for commands, shortcuts, and patterns.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel/stop Claude |
| `Ctrl+L` | Clear screen |
| `Ctrl+R` | Search command history |
| `Ctrl+V` | Paste image for analysis |
| `Ctrl+B` | Background current task |
| `Ctrl+O` | Toggle verbose output |
| `Ctrl+G` | Open input in external editor |
| `Shift+Tab` | Toggle permission mode |
| `Esc` | Stop Claude mid-action |
| `Esc` x2 | Rewind to previous state |
| `Alt+P` | Switch model |
| `Alt+T` | Toggle extended thinking |

---

## Slash Commands

```
/clear                    Reset context (use between tasks)
/compact [focus]          Summarize conversation
/config                   Open settings
/cost                     Show token usage
/help                     Get help
/init                     Generate CLAUDE.md for project
/mcp                      Manage MCP servers
/memory                   Edit CLAUDE.md files
/model                    Switch model / effort level
/permissions              View/edit permission rules
/plan                     Enter plan mode
/rename <name>            Rename session
/resume [session]         Resume previous session
/rewind                   Restore previous state
/tasks                    List background tasks
/vim                      Enable vim editing mode
```

---

## Common Prompts

### Code Understanding
```
What does [file] do?
Explain the architecture of this project
Find all places where [function] is called
Are there any bugs in [file]?
```

### Code Editing
```
Fix the bug in [file]
Add error handling to [function]
Refactor [file] to use [pattern]
Add a new function that [description]
```

### Git Operations
```
What's my current git status?
Commit my changes with a descriptive message
Create a PR with a detailed description
Show me the diff of my changes
Create a new branch called [name]
```

### Testing
```
Write tests for [function]
Run the tests and fix any failures
What's the test coverage for [file]?
```

### Investigation
```
Where is [feature] implemented?
How does [system] handle errors?
What dependencies does this project use?
```

---

## Permission Modes

| Mode | Behavior | When to Use |
|------|----------|-------------|
| **Suggest** | Asks before every action | Learning, unfamiliar codebases |
| **Auto-accept** | Runs allowed tools automatically | Trusted workflows |
| **Plan** | Read-only, no changes | Exploring, planning |

Toggle: `Shift+Tab`

---

## Permission Rules Syntax

```
# In .claude/settings.json
{
  "permissions": {
    "allow": [
      "Read",                      # Allow all file reads
      "Bash(git *)",               # Allow git commands
      "Bash(pwsh *)",              # Allow PowerShell
      "Bash(npm run *)"            # Allow npm scripts
    ],
    "deny": [
      "Read(.env)",                # Block .env files
      "Bash(rm -rf *)"            # Block destructive commands
    ]
  }
}
```

---

## File Locations

```
Project config:
  .claude/settings.json          # Shared project settings
  .claude/settings.local.json    # Personal project settings (gitignored)
  .claude/CLAUDE.md              # Project instructions
  .claude/skills/                # Custom slash commands
  .claude/agents/                # Custom subagents
  .claude/rules/                 # Path-specific rules
  .mcp.json                      # MCP server config

User config:
  ~/.claude/settings.json        # Global settings
  ~/.claude/CLAUDE.md            # Global instructions
```

---

## MCP Quick Reference

```bash
# Add servers
claude mcp add --transport http NAME URL
claude mcp add --transport stdio NAME -- command args

# Manage
claude mcp list
claude mcp remove NAME

# In session
/mcp                             # Check status, authenticate
```

---

## Hooks Quick Reference

```json
{
  "hooks": {
    "EVENT": [
      {
        "matcher": "TOOL_PATTERN",
        "hooks": [
          {
            "type": "command",
            "command": "shell-command-here"
          }
        ]
      }
    ]
  }
}
```

**Events:** `SessionStart`, `PreToolUse`, `PostToolUse`, `Stop`, `Notification`, `UserPromptSubmit`

---

## CLI Flags

```bash
claude                           # Interactive session
claude -p "prompt"               # One-off query (headless)
claude -p "prompt" --output-format json  # JSON output
claude --permission-mode plan    # Start in plan mode
claude --resume                  # Resume last session
claude --dangerously-skip-permissions    # CI/CD mode
```

---

## Best Practices

1. **Verify work**: Include tests or expected outputs so Claude can self-check
2. **Be specific**: Reference files by name, paste errors, share screenshots
3. **Manage context**: `/clear` between tasks, `/compact` when context grows
4. **Plan first**: Use plan mode for complex changes
5. **Use subagents**: Keep main context clean by delegating investigation
6. **Course-correct early**: Press `Esc` to stop, `/rewind` to undo
7. **Keep CLAUDE.md short**: Only include what Claude can't infer from code

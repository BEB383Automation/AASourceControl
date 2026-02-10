# Claude Code Exercises

Hands-on exercises to practice Claude Code skills using your AASourceControl project.

---

## Exercise 1: Bug Detective (Beginner)

**Goal:** Use Claude Code to find and fix a bug.

Your `SourceControl.ps1` file has a bug. Use Claude Code to find and fix it.

**Steps:**
1. Start Claude Code: `claude`
2. Ask: `Review SourceControl.ps1 for bugs`
3. Ask Claude to fix what it finds
4. Verify the fix by reading the file

**What you'll learn:** File reading, code analysis, targeted edits

---

## Exercise 2: Git Explorer (Beginner)

**Goal:** Use Claude Code to explore git history.

**Steps:**
1. Ask: `Show me the complete git history of this project`
2. Ask: `What branch am I on and what other branches exist?`
3. Ask: `Show me the diff between the initial commit and the current state`

**What you'll learn:** Git integration, command execution

---

## Exercise 3: PowerShell Enhancement (Beginner)

**Goal:** Add functionality to SourceControl.ps1.

**Steps:**
1. Ask Claude to add these features to `SourceControl.ps1`:
   - A function that displays the current git branch
   - A function that lists all modified files
   - A main menu that lets users choose an action
2. Ask Claude to explain each function it wrote

**What you'll learn:** Code generation, multi-function scripts

---

## Exercise 4: CLAUDE.md Customization (Beginner)

**Goal:** Personalize your CLAUDE.md for your workflow.

**Steps:**
1. Ask: `Read the current CLAUDE.md and suggest improvements`
2. Ask Claude to add sections for:
   - Your preferred PowerShell coding style
   - Common commands you use
   - Any project-specific rules
3. Verify the changes with: `Read CLAUDE.md and confirm it looks good`

**What you'll learn:** Project configuration, CLAUDE.md best practices

---

## Exercise 5: Slash Command Practice (Beginner)

**Goal:** Get comfortable with built-in slash commands.

**Steps:**
1. Start a session and ask any question
2. Run `/cost` — note your token usage
3. Run `/compact` — observe how the conversation is summarized
4. Run `/clear` — start fresh
5. Run `/model` — see available models
6. Run `/help` — browse available commands

**What you'll learn:** Session management, token awareness

---

## Exercise 6: Plan Mode Workflow (Intermediate)

**Goal:** Practice the explore-plan-implement workflow.

**Scenario:** You want to refactor SourceControl.ps1 into a proper PowerShell module.

**Steps:**
1. Start in plan mode: Press `Shift+Tab` to toggle to plan mode
2. Ask: `What would it take to convert SourceControl.ps1 into a proper PowerShell module with a .psd1 manifest?`
3. Review Claude's plan
4. Switch back to normal mode with `Shift+Tab`
5. Ask Claude to implement the plan step by step
6. Review each change before accepting

**What you'll learn:** Plan mode, structured implementation, change review

---

## Exercise 7: Create a Custom Skill (Intermediate)

**Goal:** Build a reusable slash command for your project.

**Steps:**
1. Ask Claude to create a skill file at `.claude/skills/ps-lint.md` that:
   - Reviews PowerShell files for common issues
   - Checks for proper cmdlet usage
   - Verifies error handling patterns
   - Reports findings in a structured format
2. Test it by typing `/ps-lint` in a future session

**What you'll learn:** Custom skills, reusable workflows

---

## Exercise 8: Hook Setup (Intermediate)

**Goal:** Set up an automatic hook for your project.

**Steps:**
1. Ask Claude to create a `SessionStart` hook that:
   - Displays the current branch name
   - Shows if there are uncommitted changes
   - Lists recent commits
2. The hook should be in `.claude/settings.json`
3. Start a new session to test it

**What you'll learn:** Hooks system, session automation

---

## Exercise 9: Multi-File Project (Intermediate)

**Goal:** Build a more complex project structure with Claude's help.

**Steps:**
1. Ask Claude to create a project structure:
   ```
   src/
     Get-GitStatus.ps1
     Get-GitBranches.ps1
     New-GitCommit.ps1
   tests/
     Get-GitStatus.Tests.ps1
   AASourceControl.psd1
   AASourceControl.psm1
   ```
2. Ask Claude to implement each function
3. Ask Claude to write Pester tests for `Get-GitStatus`
4. Ask: `Run the tests and show me the results`

**What you'll learn:** Project scaffolding, test-driven development

---

## Exercise 10: Context Management (Advanced)

**Goal:** Learn to manage Claude's context window effectively.

**Steps:**
1. Start a session and have a long conversation (ask 5+ questions)
2. Run `/cost` to check token usage
3. Run `/compact PowerShell module development` to summarize with focus
4. Ask a follow-up question — Claude should still have context
5. Start a completely different task
6. Run `/clear` first, then begin the new task
7. Compare token usage between compacted and cleared sessions

**What you'll learn:** Token efficiency, context management strategies

---

## Exercise 11: MCP Server Integration (Advanced)

**Goal:** Connect Claude Code to an external tool.

**Steps:**
1. In your terminal (outside Claude), add the GitHub MCP server:
   ```bash
   claude mcp add --transport http github https://api.githubcopilot.com/mcp/
   ```
2. Start a new Claude session
3. Type `/mcp` to check server status and authenticate
4. Ask Claude to list your GitHub repositories
5. Ask Claude to check issues or PRs on a repo

**What you'll learn:** MCP setup, external tool integration

---

## Exercise 12: Headless Automation (Advanced)

**Goal:** Use Claude Code in non-interactive mode.

**Steps:**
1. Run a one-off analysis:
   ```bash
   claude -p "Analyze SourceControl.ps1 and list all improvements needed"
   ```
2. Get structured output:
   ```bash
   claude -p "List all files in this project with descriptions" --output-format json
   ```
3. Create a shell script that uses Claude:
   ```bash
   #!/bin/bash
   echo "=== Project Analysis ==="
   claude -p "Give a one-paragraph summary of this project"
   echo "=== Code Quality ==="
   claude -p "Rate the code quality from 1-10 with explanation"
   ```

**What you'll learn:** Headless mode, scripting with Claude, CI/CD patterns

---

## Exercise 13: Custom Agent (Advanced)

**Goal:** Create a specialized subagent for your project.

**Steps:**
1. Ask Claude to create `.claude/agents/ps-expert.md`:
   - Name: ps-expert
   - Specialization: PowerShell best practices
   - Tools: Read, Grep, Glob, Bash
   - Instructions: Analyze PS scripts for advanced patterns
2. In a future session, ask Claude to use the ps-expert subagent:
   ```
   Use the ps-expert agent to review all PowerShell files
   ```

**What you'll learn:** Custom agents, specialized workflows

---

## Exercise 14: Full Development Cycle (Expert)

**Goal:** Complete an entire feature using Claude Code best practices.

**Scenario:** Add a "repository health check" feature to AASourceControl.

**Steps:**
1. **Plan**: Use plan mode to design the feature
2. **Branch**: Ask Claude to create a feature branch
3. **Implement**: Build the health check (checks for README, LICENSE, .gitignore, etc.)
4. **Test**: Write and run tests
5. **Commit**: Let Claude create a descriptive commit
6. **PR**: Ask Claude to create a pull request with summary

**What you'll learn:** End-to-end development workflow with Claude Code

---

## Progress Tracker

| Exercise | Difficulty | Status |
|----------|-----------|--------|
| 1. Bug Detective | Beginner | [ ] |
| 2. Git Explorer | Beginner | [ ] |
| 3. PowerShell Enhancement | Beginner | [ ] |
| 4. CLAUDE.md Customization | Beginner | [ ] |
| 5. Slash Command Practice | Beginner | [ ] |
| 6. Plan Mode Workflow | Intermediate | [ ] |
| 7. Custom Skill | Intermediate | [ ] |
| 8. Hook Setup | Intermediate | [ ] |
| 9. Multi-File Project | Intermediate | [ ] |
| 10. Context Management | Advanced | [ ] |
| 11. MCP Integration | Advanced | [ ] |
| 12. Headless Automation | Advanced | [ ] |
| 13. Custom Agent | Advanced | [ ] |
| 14. Full Dev Cycle | Expert | [ ] |

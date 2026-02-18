# CLAUDE.md - AI Assistant Guide for AASourceControl

## Repository Overview

**AASourceControl** is a minimal PowerShell demonstration repository used for learning and practicing source control workflows with GitHub. It was created by BEB383Automation in August 2020.

## Repository Structure

```
AASourceControl/
├── README.md          # Project title/header
└── SourceControl.ps1  # Primary PowerShell script
```

### Files

- **`README.md`** — Contains only the project title `# AASourceControl`. Minimal placeholder.
- **`SourceControl.ps1`** — A single-line PowerShell script that outputs a string:
  ```powershell
  Write-Out "This is my file from GitHub"
  ```

## Git History

| Commit | Message | Author | Date |
|--------|---------|--------|------|
| `7242e99` | Create SourceControl.ps1 | BEB383Automation | 2020-08-19 |
| `4e39f29` | Initial commit | BEB383Automation | 2020-08-19 |

## Branches

- `master` — Main branch with the original content
- `claude/add-claude-documentation-gCeOM` — Branch used for AI-assisted documentation updates

## Development Workflow

### Making Changes

1. Work on the appropriate feature branch (never push directly to `master` without review)
2. Make focused, descriptive commits
3. Push to the remote branch

### Git Commands

```bash
# Check current branch
git branch

# Switch to or create a branch
git checkout -b <branch-name>

# Stage and commit changes
git add <file>
git commit -m "Descriptive commit message"

# Push branch to remote
git push -u origin <branch-name>
```

### PowerShell Conventions

- Use standard PowerShell cmdlet naming (`Verb-Noun` pattern)
- Note: The existing script uses `Write-Out`, which is not a built-in PowerShell cmdlet — the correct cmdlet is `Write-Output`. Any new scripts should use standard, valid cmdlets.
- Script files use `.ps1` extension

## Key Conventions for AI Assistants

1. **Scope** — This is a learning/demo repository. Keep changes minimal and educational.
2. **PowerShell** — Use valid PowerShell syntax and standard cmdlets (`Write-Output`, `Write-Host`, etc.)
3. **Commits** — Write clear, imperative commit messages (e.g., "Add error handling to SourceControl.ps1")
4. **Branches** — Always develop on a feature branch; never push directly to `master`
5. **README** — Update `README.md` if functionality changes significantly

## Notes

- The repository is intentionally minimal — it exists to demonstrate basic GitHub source control concepts
- There are no tests, build systems, linters, or CI/CD pipelines configured
- The remote is hosted at `BEB383Automation/AASourceControl`

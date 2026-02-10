---
name: ps-review
description: Review PowerShell scripts for best practices and common issues
---

Review the specified PowerShell script(s) for the following:

1. **Cmdlet Usage**: Verify correct cmdlet names (e.g., `Write-Output` not `Write-Out`)
2. **Error Handling**: Check for try/catch blocks around operations that can fail
3. **Parameter Declarations**: Look for proper `[CmdletBinding()]` and `param()` blocks
4. **Pipeline Support**: Verify functions accept pipeline input where appropriate
5. **Comment-Based Help**: Check for `.SYNOPSIS`, `.DESCRIPTION`, `.EXAMPLE` blocks
6. **Naming Conventions**: Functions should use approved Verb-Noun format (e.g., `Get-Item`, `Set-Config`)
7. **Output**: Use `Write-Output` for data, `Write-Verbose` for diagnostics, `Write-Error` for errors

Provide a summary with:
- Issues found (with severity: critical/warning/info)
- Specific line references
- Suggested fixes for each issue

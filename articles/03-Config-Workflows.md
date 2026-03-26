### DOMAIN 3: CLAUDE CODE CONFIGURATION & WORKFLOWS (20%)

This separates people who use Claude Code from people who have configured it for a team.

The CLAUDE.md hierarchy is critical. Three levels: 
- user-level (~/.claude/CLAUDE.md)
- project-level (.claude/CLAUDE.md)
- directory-level (subdirectory files)

The exam's favourite trap: a team member missing instructions because they live in user-level config (not version-controlled, not shared).

Path-specific rules are the sleeper concept. .claude/rules/ with YAML frontmatter glob patterns like **/*.test.tsx applies conventions across the entire codebase. Directory-level CLAUDE.md cannot do this because it is directory-bound.

Plan mode vs direct execution:
- Plan mode: monolith restructuring, multi-file migration, architectural decisions
- Direct execution: single-file bug fix, one validation check, clear scope

Know context: fork in skill frontmatter (isolates verbose output). Know -p flag (non-interactive CI/CD). Know an independent review instance catches more than self-review in the same session.

Where to learn this:
- [Claude Code official docs](https://code.claude.com/docs/en/mcp) for CLAUDE.md hierarchy, rules directory, slash commands, skills frontmatter
- [Claude Code CLI Cheatsheet](https://shipyard.build/blog/claude-code-cheat-sheet/) for commands, skills, hooks, and CI/CD flags in one practical reference
- [Creating the Perfect CLAUDE.md](https://dometrain.com/blog/creating-the-perfect-claudemd-for-claude-code/) for real team configuration patterns and MCP integration

What to build: A project with CLAUDE.md hierarchy, .claude/rules/ with glob patterns, a skill using context: fork, and an MCP server in .mcp.json with env var expansion. Test plan mode on a multi-file refactor and direct execution on a single bug fix.
### DOMAIN 1: AGENTIC ARCHITECTURE & ORCHESTRATION (27%).

The exam tests three anti-patterns you need to reject on sight: parsing natural language to determine loop termination, arbitrary iteration caps as the primary stopping mechanism, and checking for assistant text as a completion indicator. All wrong.

The single biggest mistake: people assume subagents share memory with the coordinator. They do not. Subagents operate with isolated context. Every piece of information must be passed explicitly in the prompt.

The rule that will save you the most marks: when stakes are financial or security-critical, prompt instructions alone are not enough. You must be enforcing tool ordering programmatically with hooks and prerequisite gates.

Where to learn this:
- [Agent SDK Overview](https://platform.claude.com/docs/en/agent-sdk/overview) for agentic loop mechanics and subagent patterns
- [Building Agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk) for Anthropic's own best practices on hooks, orchestration, and sessions
- [Agent SDK Python repo + examples](https://github.com/anthropics/claude-agent-sdk-python) for hands-on code: hooks, custom tools, fork_session

What to build to learn: A multi-tool agent with 3-4 MCP tools, proper stop_reason handling, a PostToolUse hook normalising data formats, and a tool call interception hook blocking policy violations. This single exercise covers most of Domain 1. 
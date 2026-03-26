### DOMAIN 2: TOOL DESIGN & MCP INTEGRATION (18%)

Tool descriptions are incredibly overlooked bro, and the exam wants to test you on it.
Tool descriptions are the primary mechanism Claude uses for tool selection. If yours are vague or overlapping, selection becomes unreliable.

One sample question presents get_customer and lookup_order with near-identical descriptions causing constant misrouting. The correct fix is not few-shot examples, not a routing classifier, not tool consolidation. The fix is better descriptions.

Know the tool_choice options cold: 
- "auto" (model might return text) 
- "any" (must call a tool, picks which) 
- forced selection (must call a specific tool)

Know when each applies. Giving an agent 18 tools degrades selection reliability. Scope each subagent to 4-5 tools relevant to its role.

Where to learn this:
- [MCP Integration for Claude Code](https://code.claude.com/docs/en/mcp) for server scoping, environment variable expansion, project vs user config
- [MCP specification and community servers](https://github.com/modelcontextprotocol) for understanding the protocol and knowing when to use community servers vs custom builds
- [Claude Agent SDK TypeScript repo](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk) for tool definition patterns and structured error responses

What to build: Two MCP tools with intentionally similar functionality. Write descriptions vague enough to cause misrouting. Then fix them. Experience the difference.

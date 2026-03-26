### DOMAIN 5: CONTEXT MANAGEMENT & RELIABILITY (15%)

Smallest weighting. But mistakes here cascade everywhere. Progressive summarisation kills transactional data. 

Fix: persistent "case facts" block with extracted amounts, dates, order numbers. Never summarised. Included in every prompt.

"Lost in the middle" effect: models miss findings buried in long inputs. Place key summaries at the beginning.

Three valid escalation triggers: 
- customer requests a human (honour immediately)
- policy gaps
- inability to progress

Two unreliable triggers the exam will tempt you with: sentiment analysis and self-reported confidence scores.

Error propagation done right: structured context (failure type, attempted query, partial results, alternatives). 

Anti-patterns: silently suppressing errors or killing entire workflows on single failures.

Where to learn this:
- [Building Agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk) covers context management, error propagation, and escalation design
- [Agent SDK session docs](https://platform.claude.com/docs/en/agent-sdk/overview) for resumption, fork_session, /compact
- [Everything Claude Code repo](https://github.com/affaan-m/everything-claude-code) for battle-tested context management patterns, scratchpad files, and strategic compaction

What to build: A coordinator with two subagents. Simulate a timeout. Verify the coordinator gets structured error context and proceeds with partial results. Test with conflicting sources.

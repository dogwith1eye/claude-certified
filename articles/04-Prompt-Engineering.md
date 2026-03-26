### DOMAIN 4: PROMPT ENGINEERING & STRUCTURED OUTPUT (20%)

Two words will save you across this entire domain: be explicit.
"Be conservative" does not improve precision. "Only report high-confidence findings" does not reduce false positives. 

What works: defining exactly which issues to report versus skip, with concrete code examples for each severity level.

Few-shot examples are the highest-leverage technique tested. 2-4 targeted examples showing ambiguous-case handling with reasoning for why one action was chosen over alternatives.tool_use with JSON schemas eliminates syntax errors. But NOT semantic errors. 

Schema design: nullable fields when source data might be absent (prevents fabricated values), "unclear" enum values, "other" + detail strings.

Message Batches API: 50% savings, up to 24-hour processing, no latency SLA, no multi-turn tool calling. Batch for overnight reports. Synchronous for blocking pre-merge checks.

Where to learn this:
- [Anthropic Prompt Engineering docs](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) for few-shot patterns, explicit criteria, and structured output
- [Anthropic API Tool Use documentation](https://platform.claude.com/docs/en/release-notes/overview) for tool_use, tool_choice config, JSON schema enforcement
- The exam guide's own sample questions (Q10, Q11, Q12) are the single best study material for this domain. Work through every distractor and understand why it is wrong.

What to build: An extraction pipeline using tool_use with required, optional, and nullable fields. Add a validation-retry loop. Run a batch through the Batches API. Handle failures by custom_id.

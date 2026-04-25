# Claude Code Architect Exam Prep Pack

Based on mock score: 744 / 1000, 21 / 28 correct.

## Priority Order

1. D3: Claude Code Configuration & Workflows
   - Score: 4 / 8
   - Main gaps: CLAUDE.md persistence, Explore subagent, precise use of hooks vs instructions, thorough codebase discovery.

2. D1: Agentic Architecture & Orchestration
   - Score: 2 / 4
   - Main gaps: deterministic guardrails for safety-critical operations, forked exploration, hook enforcement boundaries.

3. D5: Context Management & Reliability
   - Score: 6 / 7
   - Main gap: lossy progressive summarisation vs context overflow.

4. Keep D2 and D4 warm
   - You scored 100% in both, but they are high-yield because questions often disguise tool-design and schema-design issues as workflow issues.

## Files

- [01_missed_questions_review.md](01_missed_questions_review.md): Every wrong answer, converted into exam rules.
- [02_d3_configuration_workflows.md](02_d3_configuration_workflows.md): CLAUDE.md, settings, skills, hooks, subagents, commands, compaction.
- [03_d1_agentic_architecture.md](03_d1_agentic_architecture.md): Orchestration, deterministic gates, forked work, subagent boundaries.
- [04_d5_context_reliability.md](04_d5_context_reliability.md): Attention, compaction, summarisation, provenance, prompt caching.
- [05_d2_d4_tooling_structured_output.md](05_d2_d4_tooling_structured_output.md): MCP tools, tool count, structured errors, schemas, retries.
- [06_practice_drills.md](06_practice_drills.md): Flashcards and mock questions with answer key.
- [07_exam_session_training_plan.md](07_exam_session_training_plan.md): Final prep sequence and exam checklist.
- [08_sources_and_confidence.md](08_sources_and_confidence.md): Which sources are official, current-product truth, or third-party mirrors.
- [09_official_vs_mirror_notes.md](09_official_vs_mirror_notes.md): Where third-party exam wording is useful and where it may drift from current Claude Code docs.
- [10_bahsim_repo_notes.md](10_bahsim_repo_notes.md): Notes on the `bahsim/cca-f-nuances` repo, including what to keep and what to treat cautiously.

## High-Yield Exam Heuristics

- If the requirement says "must always", "strongest guarantee", "cannot be skipped", or "100%", prefer deterministic enforcement: hooks, permission gates, schema constraints, or programmatic validation.
- If the task produces lots of read/search output and should not pollute the main conversation, prefer Explore or another subagent.
- If the task is reusable but not always needed, prefer a skill.
- If the instruction must apply every session, prefer CLAUDE.md.
- If the behavior must happen every time a tool is used, prefer a hook.
- If the system needs external data or actions, prefer MCP.
- If an MCP tool is ignored, first check the tool description and tool overload before blaming connectivity.
- If model output fabricates required-but-absent fields, fix the schema. Do not try to prompt away schema pressure.
- If a retry repeats the same prompt, it is usually weak. Retry with the failed output and validation error.

## Official References Used

- Claude Code extension overview: https://code.claude.com/docs/en/features-overview
- Claude Code skills: https://code.claude.com/docs/en/skills
- Claude Code subagents: https://code.claude.com/docs/en/sub-agents
- Claude Code hooks: https://code.claude.com/docs/en/hooks
- Claude Code settings: https://docs.anthropic.com/en/docs/claude-code/settings
- Claude Code memory: https://docs.anthropic.com/en/docs/claude-code/memory
- Claude Code MCP: https://docs.anthropic.com/en/docs/claude-code/mcp
- Claude Code agent teams: https://code.claude.com/docs/en/agent-teams

## Source Hygiene

- Use Anthropic-hosted docs for current Claude Code feature truth.
- Use the partner-network announcement only to confirm the certification exists publicly.
- Use third-party exam mirrors for scenario style and likely wording patterns, not as canonical product truth.

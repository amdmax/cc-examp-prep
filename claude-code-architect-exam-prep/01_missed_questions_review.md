# Missed Questions Review

This file converts each wrong answer into the rule the exam is testing.

## Q01: CLAUDE.md After /compact

Correct rule: CLAUDE.md content is persistent instruction context. It survives compaction intact.

Your mistake: You treated CLAUDE.md as normal conversation history that gets summarised.

Exam pattern:

- `/compact` summarises conversation history.
- CLAUDE.md is not ordinary conversation history.
- `/memory` edits or inspects memory files; it is not a required reload mechanism.
- `settingSources` is diagnostic; it is not a compaction-safety feature.

Fast answer cue:

If a question asks what happens to CLAUDE.md during compaction, answer: it persists because it is loaded as persistent project/user memory.

## Q02: Discovery Without Modification

Correct rule: Use the Explore subagent for read-only codebase exploration in separate context.

Your mistake: You selected a nonexistent `--dry-run` flag for plan mode.

Exam pattern:

- Explore is for read-only discovery, file search, code search, and understanding code without edits.
- It keeps exploration output out of the main context.
- `allowedTools` can restrict tools, but it is a blunt session-level configuration, not the purpose-built answer.
- Hooks can block writes, but that is unnecessary complexity for exploration.

Fast answer cue:

If the user wants "first explore the codebase before changing anything", choose Explore subagent.

## Q03: Integration Tests Being Mocked

Correct rule: When behavior is underspecified, improve CLAUDE.md with concrete criteria and examples.

Your mistake: You tried to ban mocks with a hook.

Exam pattern:

- The issue is missing required integration tests, not the existence of mocks.
- Mocks can be valid in unit tests.
- Use CLAUDE.md for persistent project standards.
- Add specific acceptance criteria: real database connection, API contract assertion, rollback migration test, fixtures, examples.

Fast answer cue:

If Claude is doing a plausible but wrong interpretation of a vague standard, strengthen CLAUDE.md. If you need guaranteed enforcement, use hooks or gates.

## Q10: Destructive SQL Before Rollback Verification

Correct rule: Use a programmatic prerequisite gate that blocks destructive execution until rollback verification succeeds.

Your mistake: You chose sandbox execution. Sandboxes test whether a migration runs, not whether rollback exists.

Exam pattern:

- "Strongest guarantee" means prompt instructions and LLM reviews are insufficient.
- Safety-critical destructive operations require deterministic gates.
- The gate should block the dangerous tool call itself.
- The condition is specific: DROP or ALTER TABLE DROP must not execute until rollback verification returns success.

Fast answer cue:

If destructive action must not happen before a precondition, answer with a programmatic precondition gate.

## Q12: Inconsistent Java Package Names

Correct rule: Use a PostToolUse hook to inspect and normalize written files.

Your mistake: You chose stronger prompt instructions with examples.

Exam pattern:

- Naming convention is deterministic.
- Broken package names break imports and builds.
- Hooks are the right mechanism when every write must be corrected or checked.
- PostToolUse is appropriate because the file exists on disk after the write.

Fast answer cue:

If the rule is mechanical and must be true for every written file, use PostToolUse.

## Q18: Superficial Pipeline Explanation

Correct rule: Use Explore with very thorough discovery for complex cross-file codebase analysis.

Your mistake: You suggested listing all 15 classes manually.

Exam pattern:

- The developer may not know which files are involved.
- A normal agent may optimize for a small number of reads.
- Explore is purpose-built to trace references, inheritance, callback chains, and code paths.
- Splitting across independent sessions loses cross-package context.

Fast answer cue:

If the first analysis was shallow and the code path spans many files, use a thorough Explore subagent.

## Q26: Wrong Class Names After Progressive Summarisation

Correct rule: Progressive summarisation is lossy and can drop critical cross-module facts.

Your mistake: You blamed context overflow or hallucination.

Exam pattern:

- The context window was not full.
- The team intentionally summarised modules and discarded source details.
- Summaries may compress "renamed A to B" into vague text like "various refactoring changes".
- Critical global facts need a persistent facts block, index, or explicit changelog outside lossy summaries.

Fast answer cue:

If a later answer uses stale facts that were once summarised away, blame lossy summarisation, not file caching or overflow.

## Weak-Point Summary

Your wrong answers cluster into three habits:

1. You sometimes choose prompt instructions where deterministic enforcement is needed.
2. You sometimes choose generic workflow modes where the exam expects a specific Claude Code feature.
3. You sometimes diagnose failures as context overflow when the real issue is lossy summarisation or attention.


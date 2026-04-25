# Exam Session Training Plan

Use this plan for the final preparation cycle.

## Goal

Raise the weak domains enough that you pass comfortably even if the exam has more D1/D3 questions than the mock.

Target:

- D3: from 50% to 80%+
- D1: from 50% to 75%+
- Keep D2, D4, D5 stable

## Day 1: Fix D3

Read:

1. `02_d3_configuration_workflows.md`
2. D3 sections in `01_missed_questions_review.md`

Drill:

- Recite the feature selection matrix without looking.
- Explain the difference between:
  - CLAUDE.md vs skill.
  - skill vs subagent.
  - PreToolUse vs PostToolUse.
  - `matcher` vs `if`.
  - Explore vs plan mode.

Pass condition:

- You can answer every D3 cue in under 10 seconds.

## Day 2: Fix D1

Read:

1. `03_d1_agentic_architecture.md`
2. Q10, Q12, Q18 in `01_missed_questions_review.md`

Drill:

- For every scenario, ask: "Is this a preference, an isolated task, or a guarantee?"
- If it is a guarantee, choose a hook, gate, schema, or permission boundary.
- If it is isolated discovery, choose Explore.
- If it is parallel strategy analysis from the same baseline, choose fork sessions.

Pass condition:

- You stop choosing stronger prompts for deterministic requirements.

## Day 3: Reliability Review

Read:

1. `04_d5_context_reliability.md`
2. `05_d2_d4_tooling_structured_output.md`

Drill:

- Diagnose each reliability symptom:
  - Stale facts after summarisation.
  - Vague middle summaries.
  - Missed late-document details.
  - Tool result context bloat.
  - High confidence on novel document format.
  - Empty result hiding auth failure.

Pass condition:

- You can name the root cause and the fix for each symptom.

## Final Hour Before Exam

Do only these:

1. Read the "High-Yield Exam Heuristics" in `README.md`.
2. Run through the flashcards in `06_practice_drills.md`.
3. Answer the 15 mock questions without looking.
4. Review only the questions you missed.

Do not reread all notes in the final hour. The goal is fast recall.

## Exam Answering Checklist

For each question, underline the constraint:

- "must always" -> deterministic enforcement.
- "before execution" -> PreToolUse or gate.
- "after file write" -> PostToolUse.
- "understand without modifying" -> Explore.
- "shared by team" -> project `.claude/...`.
- "personal across projects" -> `~/.claude/...`.
- "verbose output" -> subagent or `context: fork`.
- "external system" -> MCP.
- "too many tools" -> role-specific agents.
- "absent source info" -> null/human review, not fabrication.
- "fixable validation error" -> retry with error feedback.
- "long document misses later facts" -> attention dilution.
- "middle items vague" -> lost-in-the-middle.
- "summaries lost rename" -> lossy summarisation.

## Red-Flag Wrong Answers

Be suspicious of answers that say:

- "Just add a stronger prompt" when the requirement is deterministic.
- "Use a validation subagent" when a hook or gate can enforce directly.
- "Read all files" before Grep or Glob.
- "Increase context window" when the document already fits.
- "Retry with the same prompt" after a structured validation failure.
- "Silently skip failed source."
- "Use confidence score instead of provenance."
- "Disable Bash entirely" to make an MCP tool more attractive.


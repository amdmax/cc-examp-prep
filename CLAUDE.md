# CLAUDE.md

## Project Overview

This is an exam preparation repository for the **Claude Certified Architect, Foundations** certification. It consolidates study material, practice drills, missed-question analysis, and source-confidence notes derived from multiple reference sources.

## Structure

All content lives under `claude-code-architect-exam-prep/`:

| File | Purpose |
|------|---------|
| `01_missed_questions_review.md` | Every wrong answer from the mock exam, converted into exam rules |
| `02_d3_configuration_workflows.md` | D3: CLAUDE.md, settings, skills, hooks, subagents, commands, compaction |
| `03_d1_agentic_architecture.md` | D1: Orchestration, deterministic gates, forked work, subagent boundaries |
| `04_d5_context_reliability.md` | D5: Attention, compaction, summarisation, provenance, prompt caching |
| `05_d2_d4_tooling_structured_output.md` | D2/D4: MCP tools, tool count, structured errors, schemas, retries |
| `06_practice_drills.md` | Flashcards and mock questions with answer key |
| `07_exam_session_training_plan.md` | Final prep sequence and exam checklist |
| `08_sources_and_confidence.md` | Source classification: official, current-product, or third-party mirror |
| `09_official_vs_mirror_notes.md` | Where third-party wording is useful vs where it may drift from current docs |
| `10_bahsim_repo_notes.md` | Notes on the `bahsim/cca-f-nuances` repo |

## Source Hierarchy

When content from different sources conflicts, apply this priority order:

1. **Official Anthropic docs** (`docs.anthropic.com`, `code.claude.com/docs`) — authoritative for current feature behavior
2. **Anthropic Skilljar training** — good for terminology and concepts
3. **Third-party mirrors** (`claudecertifiedarchitect.net`, `bahsim/cca-f-nuances`) — useful for question style and distractor patterns only, not canonical product truth

## Working in This Repo

- When adding new study notes, place them in `claude-code-architect-exam-prep/` and update `README.md`.
- Always tag content with its source and confidence level (`High` / `Medium` / `Low`) as defined in `08_sources_and_confidence.md`.
- Do not treat third-party mirror wording as authoritative if it conflicts with current Anthropic docs.

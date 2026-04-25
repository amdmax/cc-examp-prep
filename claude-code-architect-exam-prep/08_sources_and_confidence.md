# Sources and Confidence

This file separates official Anthropic facts from current product documentation and third-party exam mirrors.

## Confidence Levels

- `High`: Official Anthropic-hosted source, current product truth, or direct announcement.
- `Medium`: Public mirror or third-party source that matches multiple observed exam patterns, but is not authoritative.
- `Low`: Unverified community claims, paraphrases without citations, or stale product references.

## Official Anthropic Confirmation of the Certification

Confidence: `High`

What is confirmed:

- Anthropic publicly announced `Claude Certified Architect, Foundations`.
- It is part of the Claude Partner Network launch.
- It is positioned as a technical certification for partners and solution architects building production Claude applications.

Source:

- Anthropic announcement:
  https://www.anthropic.com/news/claude-partner-network

What is not publicly exposed there:

- Full exam guide
- Official sample question bank
- Public scoring blueprint with all exact domain descriptions
- Official public answer explanations

## Current Product Truth for Claude Code

Confidence: `High`

Use these docs to settle current-feature disputes:

- Claude Code overview:
  https://code.claude.com/docs/en/features-overview
- Subagents:
  https://code.claude.com/docs/en/sub-agents
- Skills:
  https://code.claude.com/docs/en/skills
- Hooks:
  https://code.claude.com/docs/en/hooks
- Memory:
  https://docs.anthropic.com/en/docs/claude-code/memory
- Settings:
  https://docs.anthropic.com/en/docs/claude-code/settings
- MCP:
  https://docs.anthropic.com/en/docs/claude-code/mcp
- Agent teams:
  https://code.claude.com/docs/en/agent-teams

Current facts we should trust from these docs:

- `Explore` is a real built-in Claude Code subagent.
- `CLAUDE.md` acts as persistent memory and survives `/compact`.
- Hooks use lifecycle semantics such as `PreToolUse` and `PostToolUse`.
- Skills are the current reusable workflow mechanism.
- MCP is the external-tool integration mechanism.

## Anthropic Skilljar Training

Confidence: `High` for existence of training, `Medium` for mapping directly to exam wording

Visible public training pages:

- Claude Code 101:
  https://anthropic.skilljar.com/claude-code-101
- Introduction to subagents:
  https://anthropic.skilljar.com/introduction-to-subagents
- Introduction to agent skills:
  https://anthropic.skilljar.com/introduction-to-agent-skills
- Introduction to MCP:
  https://anthropic.skilljar.com/introduction-to-model-context-protocol

Use:

- Good for current product concepts and terminology.
- Not sufficient evidence for exact certification question wording.

## Third-Party Exam Mirror

Confidence: `Medium`

Public source:

- https://claudecertifiedarchitect.net/

Why it is useful:

- Its scenario style matches the mock-exam pattern you shared.
- It uses the same families of tradeoffs:
  - deterministic enforcement vs prompt guidance
  - tool-description quality vs tool overload
  - project-shared vs user-scoped Claude Code configuration
  - reliability diagnosis such as retries, provenance, and structured errors

Why it is not canonical:

- It is not on an Anthropic domain.
- Some Claude Code product-surface details may reflect older or alternate wording.
- It may preserve exam-guide structure while drifting on exact product terminology.

## Third-Party Nuance Repository

Confidence: `Medium`

Public source:

- https://github.com/bahsim/cca-f-nuances

Why it is useful:

- It is organized around exam traps and near-duplicate scenarios where one key word flips the answer.
- It is especially good at:
  - deterministic enforcement vs prompt guidance
  - description quality vs tool overload
  - lossy summarisation vs persistent facts
  - silent-failure elimination

Why it is not canonical:

- It is still a third-party repo.
- Some product-surface guidance appears more specific or older than the current public Claude Code docs.
- Use it for reasoning patterns, not for settling current official feature names or configuration paths.

## How to Use These Sources Safely

1. For "does this Claude Code feature exist?" questions:
   use current Anthropic docs first.

2. For "does the certification itself publicly exist?" questions:
   use the Anthropic partner announcement.

3. For "what style of scenarios and distractors should I expect?" questions:
   use the third-party mirror as a pattern source, not a source of truth.

4. If a mirror example conflicts with current Claude Code docs:
   trust the current Anthropic docs and treat the mirror as stale on product specifics.

## Training Rule

When preparing for the exam:

- Trust official docs for feature behavior.
- Trust mirrors only for likely question style.
- Do not memorize third-party wording if it conflicts with current product documentation.

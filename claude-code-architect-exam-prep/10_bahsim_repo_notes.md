# Notes on `bahsim/cca-f-nuances`

Repository reviewed:

- https://github.com/bahsim/cca-f-nuances

Local inspection summary:

- The repo is a third-party nuance bank of exam-style traps.
- Its strongest value is not "facts about Claude Code."
- Its strongest value is "how exam distractors flip based on one decisive constraint."

## Confidence

Overall confidence: `Medium`

Why:

- The repo is public and internally coherent.
- Its case-study structure matches the pattern in your mock exam.
- It is still not Anthropic-hosted and should not override current Anthropic docs on product details.

## What Is Genuinely Useful

The repo is strong on these exam-prep patterns:

1. `Programmatic enforcement vs prompt enforcement`
- High value.
- This matches your biggest original weakness.
- Keep the rule:
  safety/financial/data-integrity consequence -> code gate or hook
  calibration/judgment problem -> prompt plus examples

2. `Tool cardinality vs description quality`
- High value.
- Good discriminator:
  small toolset + wrong tool -> improve descriptions
  large toolset + wrong tool -> reduce tool count / split roles

3. `Lossy summarisation vs persistent facts sidecar`
- High value.
- Matches the D5 trap you missed.
- Keep the rule:
  precise values, IDs, promises, and renames should live in a non-lossy facts block rather than relying on summaries.

4. `Silent failure is almost always a wrong answer`
- Very high value.
- This is one of the best universal elimination rules in the repo.
- If an answer says:
  - silently skip
  - return empty success
  - suppress the error
  - continue without informing the coordinator
  it is almost certainly wrong.

5. `Scenario disclaimers are load-bearing`
- High value.
- The repo repeatedly emphasizes that phrases like:
  - "descriptions are well-written"
  - "third-party tool you cannot modify"
  - "stakeholders rejected filtering"
  are there to eliminate otherwise-plausible answers.
- This is useful exam technique.

## What To Treat Cautiously

The repo is weaker on exact Claude Code product-surface details.

Be cautious with:

1. `.claude/rules/` as the default answer
- The repo uses examples like `.claude/rules/testing.md` with `applyTo`.
- Current public Anthropic docs and current Claude Code guidance put more emphasis on:
  - `CLAUDE.md`
  - skills
  - hooks
  - settings
- That means the repo may preserve an exam or product-surface framing that does not perfectly match current public documentation.

2. Command-centric phrasing vs skills-centric phrasing
- Some third-party materials still frame shared workflows as commands first.
- Current Claude Code docs emphasize skills as the main reusable workflow concept.

3. Numeric thresholds presented as hard rules
- Example: exact cutoffs like "8-10 tools" or "4-5 tools."
- These are directionally useful, but you should treat them as exam heuristics, not protocol-level guarantees.

## Best Material in the Repo

These files are worth rereading before mocks:

- `13-programmatic-vs-prompt-enforcement.md`
- `14-tool-cardinality-vs-description-quality.md`
- `07-long-conversation-drift-facts-block-vs-summarization.md`
- `16-silent-failure-meta-trap.md`

## How To Use This Repo Safely

Use it for:

- trap recognition
- distractor elimination
- learning which single word in a scenario flips the answer

Do not use it for:

- settling whether a Claude Code feature exists
- choosing current official terminology when it conflicts with Anthropic docs
- memorizing exact file paths or config surfaces without checking current docs

## Practical Rule

When a `bahsim/cca-f-nuances` case conflicts with current Anthropic docs:

1. Keep the decision principle.
2. Replace the product wording with the current official Claude Code terminology.

Example:

- Keep:
  shared team standard belongs at workspace/project scope
- But if the repo says a path or mechanism that does not match current docs, answer using the current official surface such as repository `CLAUDE.md`, project skills, hooks, or project settings as appropriate.

## Bottom Line

This repo is one of the better third-party exam-prep sources for nuance and trap recognition.
Use it as an exam-reasoning supplement.
Do not let it outrank current Anthropic docs on product truth.


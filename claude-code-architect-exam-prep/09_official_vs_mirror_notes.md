# Official vs Mirror Notes

This file keeps the exam-prep pack honest. It explains where third-party exam mirrors are useful and where they can mislead.

## What Mirrors Are Good For

Third-party exam mirrors are useful for:

- Scenario shape
- Distractor style
- Common exam verbs such as:
  - "best first fix"
  - "strongest guarantee"
  - "most likely cause"
  - "best architectural fix"
- The exam's habit of offering several plausible options where one is more purpose-built than the others

These mirrors are especially useful for drilling the exam's preferred decision patterns:

- Pick deterministic enforcement over prompting for hard guarantees.
- Pick the most purpose-built Claude Code feature over a generic workaround.
- Pick structured error signaling over ambiguous empty success.
- Pick schema fixes over trying to prompt away fabrication.

## Where Mirrors Can Drift

Mirrors are weaker on product-surface details that can change over time.

Common drift areas:

- Old command-centric framing vs current skills-centric workflow framing
- Exact naming and positioning of subagents
- Hook syntax and path-filtering details
- Product packaging and UI terminology

Example:

- A mirror might describe a shared custom command path as the primary mechanism.
- Current Claude Code docs emphasize skills as the main reusable workflow mechanism.
- Both may point at similar intent, but for current-product truth, the official docs win.

## Safe Interpretation Rules

If a mirror scenario asks about a Claude Code feature:

1. Identify the underlying behavior being tested.
2. Map that behavior onto current official docs.
3. Answer with the current, most purpose-built feature name.

Example mappings:

- "read-only discovery before editing" -> `Explore`
- "always-loaded project standards" -> repository `CLAUDE.md`
- "team-shared reusable workflow not always loaded" -> project skill
- "auto-fix after write" -> `PostToolUse`
- "block before destructive action" -> `PreToolUse` or programmatic gate

## Publicly Observed Exam-Style Patterns

Across the mirror examples and your own mock results, the strongest recurring patterns are:

- Hard guarantees beat prompt wording.
- Read-only codebase understanding points to `Explore`.
- Verbose on-demand workflows point to skills plus isolated context when needed.
- Few tools plus wrong choice points to poor tool description.
- Many tools plus wrong choice points to role-specific agent split.
- Missing source data should not be fabricated or naively retried.
- Provenance must include claim-to-source mapping plus time context.
- Reliability failures must be diagnosed precisely:
  - attention dilution
  - lost-in-the-middle
  - lossy summarisation
  - context overflow

## Practical Study Guidance

When you review third-party wording:

- Extract the decision rule, not the sentence.
- Normalize the feature name to current docs.
- Ignore stale surface syntax if the underlying architecture pattern is still the same.

Bad study habit:

- Memorizing a mirror's exact product wording if it conflicts with current Anthropic docs.

Good study habit:

- Memorizing the exam's decision criteria, then expressing them with current official terminology.

## Bottom Line

Use mirrors to learn how the exam tries to trick you.
Use Anthropic docs to learn what the product actually does today.
If the two diverge, answer with the current product truth and the most purpose-built mechanism.


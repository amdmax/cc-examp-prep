# D1: Agentic Architecture & Orchestration

D1 questions are usually about choosing the right orchestration boundary.

## Core Principle

Use the weakest mechanism that gives the required guarantee:

- Prompt instruction: good for preferences and soft guidance.
- CLAUDE.md: good for persistent standards and examples.
- Subagent: good for isolated or parallel reasoning.
- Hook/gate: required for deterministic enforcement.
- External system check: required when truth lives outside the model.

## Prompt vs Deterministic Enforcement

Prompt instructions are probabilistic. They reduce mistakes but do not eliminate them.

Use prompts or CLAUDE.md when:

- The rule is qualitative.
- A mistake is recoverable.
- Examples clarify expected style.
- The model misunderstood a vague requirement.

Use hooks or gates when:

- The rule is mechanical.
- A mistake breaks builds, imports, deployments, data, or security.
- The question says "strongest guarantee".
- The question says "must not execute until".
- The question involves destructive operations.

Examples:

| Scenario | Correct mechanism |
| --- | --- |
| Package declaration must match `com.company.service.<name>` | PostToolUse normalization |
| SQL DROP must wait for rollback verification | Programmatic prerequisite gate before SQL execution |
| Every Java file must be formatted | PostToolUse formatter |
| Integration test definition is vague | Better CLAUDE.md criteria and examples |

## Subagents

Subagents have isolated context and can have restricted tools.

Use subagents for:

- Read-heavy discovery.
- Multiple independent analyses.
- Role-specific review.
- Keeping large output out of the main context.
- Separating responsibilities such as security review, performance review, and test review.

Do not use subagents as deterministic enforcement. A review subagent is still model-based and can miss violations.

## Explore Subagent

Explore is read-only and optimized for codebase discovery.

Use it for:

- "Understand before changing."
- "Trace this pipeline across many files."
- "Find all relevant classes."
- "Map callbacks, inheritance, or event chains."

Exam distinction:

- More specific prompting in the main session can help, but Explore is the designed tool for thorough codebase discovery.

## Forked Sessions and Parallel Exploration

Use forked sessions when you want multiple branches of reasoning from the same baseline.

Example:

- Branch A explores decomposition by business capability.
- Branch B explores decomposition by data ownership.

Why fork:

- Both branches inherit the same baseline context.
- The analyses do not contaminate each other.
- You preserve both results.

Do not substitute:

- Separate terminals: they lack shared baseline context.
- One resumed linear session: the analyses cross-contaminate.

## Agent Teams

Agent teams coordinate multiple Claude Code sessions. They are useful when multiple agents need independent context and direct communication.

Use agent teams for:

- Parallel research.
- Competing debugging hypotheses.
- Multiple reviewers working independently.
- Team-lead style synthesis.

Exam caution:

- Agent teams are heavier than subagents.
- Use a subagent when one isolated helper is enough.
- Use teams when you need multiple independent sessions or peer-to-peer coordination.

## Enforcement Boundary

Place the guard where the condition must be true.

Bad boundary:

- Check for Dockerfile at service creation when the workflow allows Dockerfile to be added later.

Good boundary:

- Check for Dockerfile before merge, release, or deployment.

Exam rule:

If compliance only matters when an artifact is complete, enforce at the completion boundary.

## Safety-Critical Pattern

For dangerous actions:

1. Detect the risky operation programmatically.
2. Check the required precondition with a deterministic tool.
3. Block execution until the precondition returns success.
4. Return structured feedback to the agent.

Example:

```text
SQL tool call contains DROP TABLE
-> gate checks rollback verification status
-> if no verified rollback, block SQL execution
-> tell Claude to create or verify rollback first
```

## D1 Practice Cues

- "Sometimes skips" -> prompts already failed; add a deterministic guard.
- "Two strategies in parallel" -> fork sessions.
- "Read-only exploration" -> Explore.
- "Review generated output" -> subagent is okay for advisory review, not hard guarantee.
- "Must be true before deploy/merge" -> check at deploy/merge, not earlier.


# Practice Drills

Use this file actively. Answer first, then check the key.

## Flashcards

Q: What survives `/compact`: CLAUDE.md or conversation details?
A: CLAUDE.md survives intact; conversation details are summarised.

Q: What feature gives read-only codebase exploration in isolated context?
A: Explore subagent.

Q: What feature should run a formatter after Claude writes a file?
A: PostToolUse hook.

Q: What feature should block destructive SQL before execution?
A: PreToolUse/programmatic prerequisite gate.

Q: What field path-filters hook handlers?
A: `if`, using permission-rule syntax.

Q: What field path-filters skills?
A: `paths`.

Q: What is the best home for team-shared reusable workflow instructions?
A: `.claude/skills/<skill-name>/SKILL.md`.

Q: What is the best home for always-on project coding standards?
A: Repository CLAUDE.md.

Q: When should fields be nullable in extraction schemas?
A: When the source may legitimately omit them.

Q: What is the strongest fix for tool overload?
A: Split into role-specific agents with about 4 to 5 tools each.

Q: If an API key expires, should an MCP tool return empty data?
A: No. It should return a structured error.

Q: What causes stale facts after summarise-and-discard workflows?
A: Lossy progressive summarisation.

Q: What causes vague summaries for middle commits in a long list?
A: Lost-in-the-middle effect.

Q: What fixes attention dilution in long documents?
A: Section-level extraction plus integration pass.

Q: What metadata must accompany sourced business claims?
A: Claim-source mapping, represented period/date, and refresh or publication timestamp.

## Mock Questions

### 1. CLAUDE.md and Compaction

A team keeps code generation rules in repository CLAUDE.md. After `/compact`, Claude still follows those rules. Why?

A. `/compact` summarised the rules but preserved their main ideas.
B. CLAUDE.md is persistent memory loaded outside ordinary conversation history.
C. `/memory` automatically reloaded the rules after compaction.
D. `settingSources` marked the rules as safe.

### 2. Hook Timing

Claude writes Python files and the team wants Black to format them automatically. Which hook is best?

A. PreToolUse on Read.
B. PreToolUse on Write.
C. PostToolUse on Write/Edit.
D. UserPromptSubmit.

### 3. Destructive SQL

An agent may run `DROP TABLE`. It must verify a rollback first. Strongest guarantee?

A. Add a stronger prompt.
B. Ask a review subagent to inspect the SQL.
C. Run in a sandbox first.
D. Programmatically block destructive SQL until rollback verification succeeds.

### 4. Exploration

A developer asks Claude to understand a callback-heavy pipeline before refactoring. The first answer reads only three files. Best next step?

A. Use Explore with high thoroughness.
B. Ask for a plan.
C. Start three unrelated sessions.
D. Add "be thorough" to CLAUDE.md.

### 5. Hook Path Filtering

A link checker should run only for writes under `docs/`. What determines whether the hook fires?

A. `paths: ["docs/**"]` in hook config.
B. Directory-local hook config under `docs/`.
C. `if: "Write(docs/**)"` or equivalent permission-rule syntax.
D. Skill frontmatter.

### 6. Tool Overload

An enterprise agent has 25 tools and frequently chooses the wrong database query tool. Best architectural fix?

A. Improve all 25 descriptions.
B. Disable Bash.
C. Split into role-specific agents with small tool sets.
D. Force every query through one universal tool.

### 7. Sparse MCP Tool

An MCP database tool exists but Claude uses Bash with a CLI instead. There are only five tools total. Likely fix?

A. Improve the MCP tool description to explain structured typed results and pagination.
B. Remove all Bash access.
C. Increase context window.
D. Add retries.

### 8. Schema Fabrication

The extraction schema requires 15 fields, but some documents contain only 8. The model fabricates the rest. Best fix?

A. Add "do not fabricate" to the prompt.
B. Make absent fields optional or nullable.
C. Retry each extraction three times.
D. Use free-form JSON.

### 9. Missing Information

Document A has line items that do not sum to total. Document B lacks a department field in source. Best retry plan?

A. Retry both with same prompt.
B. Retry A with validation error; send B to human review.
C. Retry B only.
D. Skip both.

### 10. Stale Rename

A documentation system summarises each module and discards source. Later docs use an old class name that was renamed in a summarised module. Cause?

A. Claude cached stale source.
B. Context window overflow.
C. Lossy summarisation dropped the rename detail.
D. Temperature was too high.

### 11. Skill Scope

A team wants everyone who clones the repo to use `/generate-docs`. Where should it live?

A. `~/.claude/skills/generate-docs/SKILL.md`
B. `.claude/skills/generate-docs/SKILL.md`
C. `~/.claude/settings.json`
D. `/tmp/generate-docs.md`

### 12. Verbose Skill Output

The skill generates 200+ lines per endpoint and should not pollute the main conversation. What frontmatter helps?

A. `context: fork`
B. `paths: ["**/*.md"]`
C. `settingSources: compact`
D. `disableAllHooks: true`

### 13. Provenance

A report says revenue grew 15% from Snowflake and market size grew 22% from a six-month-old API report. What provenance is required?

A. A generic list of all sources at the end.
B. Confidence scores only.
C. Claim-source mappings with represented period and refresh/publication timestamps.
D. No provenance if numbers look plausible.

### 14. Attention Dilution

A 50-page contract fits in context but late financial terms are missed. Best fix?

A. Larger context model.
B. More emphatic instruction.
C. Per-section extraction plus integration pass.
D. More naive retries.

### 15. Enforcement Boundary

A service may get its Dockerfile later in the workflow, but must have one before deployment. Where should the check run?

A. At service creation only.
B. On every file write.
C. Before deployment or merge.
D. In a prompt reminder.

## Answer Key

1. B
2. C
3. D
4. A
5. C
6. C
7. A
8. B
9. B
10. C
11. B
12. A
13. C
14. C
15. C

## One-Minute Drill

Say the correct feature out loud:

- Always-on standards: CLAUDE.md.
- On-demand workflow: skill.
- Verbose on-demand workflow: skill with `context: fork`.
- Read-only discovery: Explore.
- Parallel independent strategy branches: fork sessions.
- Deterministic post-write correction: PostToolUse.
- Deterministic pre-execution block: PreToolUse or gate.
- External data/action: MCP.
- Too many tools: split agents.
- Absent extraction field: nullable schema.
- Fixable validation error: retry with error feedback.
- Unknown format with high confidence: stratified sampling or review.


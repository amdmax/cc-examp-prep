# D3: Claude Code Configuration & Workflows

D3 was your weakest domain. Treat this as the main study file.

## Feature Selection Matrix

| Need | Best feature | Why |
| --- | --- | --- |
| Always-on project conventions | `CLAUDE.md` | Loaded at session start and used as persistent memory |
| Team-shared reusable workflow | Project skill in `.claude/skills/<name>/SKILL.md` | Version-controlled and loaded on demand |
| Personal reusable workflow | User skill in `~/.claude/skills/<name>/SKILL.md` | Available across projects |
| Read-only codebase discovery | Explore subagent | Separate context, read-only tools |
| Complex side task with lots of output | Subagent | Keeps bulky search/read output out of main context |
| Deterministic behavior after file writes | `PostToolUse` hook | Runs after the tool succeeds and can inspect the result |
| Deterministic blocking before risky action | `PreToolUse` hook or permission gate | Blocks before execution |
| External service or database access | MCP server | Adds tools/resources/prompts for external systems |
| Share a bundle of skills, hooks, agents, MCP | Plugin | Packaging and distribution layer |

## CLAUDE.md

Use CLAUDE.md for persistent context:

- Coding standards.
- Architecture decisions.
- Common commands.
- Project-specific test requirements.
- Review checklists.

Key exam facts:

- CLAUDE.md files load automatically.
- They persist through `/compact`.
- They are not ordinary chat history.
- `/memory` lets you view or edit memory files; it is not a reload command.
- CLAUDE.md is best for "what should Claude know every session?"

Conflict rule:

- CLAUDE.md content is additive.
- More specific project or directory instructions typically win over broad user-level preferences.
- For strict enforcement, use settings permissions or hooks instead of relying only on memory.

## Settings

Use `settings.json` for configuration, not project knowledge.

Common locations:

- User: `~/.claude/settings.json`
- Shared project: `.claude/settings.json`
- Local project: `.claude/settings.local.json`
- Managed policy: organization-controlled

Exam trap:

- Settings precedence is not the same as CLAUDE.md memory behavior.
- `settingSources` tells where settings came from. It does not mark anything as compaction-safe.

## Skills

Use skills for reusable procedures and reference material that should not always load into context.

Project skill:

```text
.claude/skills/generate-api-docs/SKILL.md
```

Personal skill:

```text
~/.claude/skills/my-workflow/SKILL.md
```

Useful frontmatter:

```yaml
---
name: generate-api-docs
description: Generate API reference documentation from source files.
context: fork
agent: Explore
disable-model-invocation: true
---
```

Exam rules:

- Skill descriptions are lightweight; full content loads when invoked.
- Use project skills for team-shared workflows.
- Use `context: fork` when the skill produces verbose output or should run isolated.
- Use `disable-model-invocation: true` for workflows you want only the user to trigger.
- Skills can include supporting files, examples, templates, and scripts.
- Custom commands have effectively been merged into skills, but old `.claude/commands/` files still work.

## Subagents

Use subagents for isolated execution context.

Built-in subagents to know:

- Explore: read-only codebase search and analysis.
- Plan: read-only research during plan mode.
- General-purpose: complex multi-step work that may modify files.

Explore is the high-yield one for this exam.

Use Explore when:

- The task is discovery before modification.
- The task spans many files.
- You need thorough tracing of references, inheritance, or callbacks.
- You want to keep read/search output out of the main context.

Do not confuse:

- Plan mode: helps plan work. It is not a generic dry-run simulator.
- Explore: performs read-only discovery in isolated context.

## Hooks

Hooks are deterministic scripts or handlers that run on lifecycle events.

Core distinction:

- `PreToolUse`: after Claude forms tool parameters, before the tool executes.
- `PostToolUse`: after the tool successfully executes.

Use `PreToolUse` for:

- Blocking destructive commands.
- Enforcing prerequisite checks before a risky tool call.
- Denying access to forbidden paths or operations.

Use `PostToolUse` for:

- Formatting files after writes.
- Checking files that now exist on disk.
- Normalizing generated code.
- Adding feedback after a tool result.

Matcher vs `if`:

- `matcher` selects the tool or event field, for example `Edit|Write`.
- `if` uses permission-rule syntax to filter tool name plus arguments, for example `Edit(*.ts)` or `Write(docs/**)`.
- There is no hook `paths:` field. `paths:` belongs to skills or path-specific rules, not hooks.

Example:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "if": "Write(docs/**)",
            "command": ".claude/hooks/check-doc-links.sh"
          }
        ]
      }
    ]
  }
}
```

Exam trap:

- PreToolUse cannot format a file that has not been written yet.
- PostToolUse cannot prevent the tool call from happening, but it can provide feedback and trigger remediation.
- For destructive operations, block before execution.

## MCP

MCP connects Claude Code to external systems and tools.

Scopes:

- Local: private to current project.
- Project: shared via `.mcp.json`.
- User: available across projects.

Exam rules:

- Use MCP for external databases, APIs, issue trackers, docs, and services.
- Improve MCP tool descriptions when Claude ignores the right tool.
- MCP tool outputs should be structured, paginated, and error-aware.
- MCP tools can be matched in hooks using names like `mcp__server__tool`.

## Commands To Remember

- `/compact [instructions]`: summarize conversation history to reduce context.
- `/memory`: view or edit memory files.
- `/agents`: manage subagents.
- `/mcp`: manage MCP connections and auth.
- `/config`: view or modify configuration.
- `/permissions`: view or update permissions.
- `/init`: initialize project memory.

## Practice Cues

When you see:

- "Available to every team member who clones the repo" -> project `.claude/...`, not user home.
- "Verbose output should not flood main context" -> `context: fork` or subagent.
- "Read-only discovery" -> Explore.
- "Automatically run after every file write" -> PostToolUse hook.
- "Block dangerous operation until condition is met" -> PreToolUse or programmatic prerequisite gate.
- "Path-filtered hook" -> `if`, not `paths`.


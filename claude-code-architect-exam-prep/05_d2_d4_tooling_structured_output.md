# D2 and D4: Tooling, MCP, Prompting, Structured Output

You scored 100% in D2 and D4, but these concepts appear inside other domains.

## Tool Selection Reliability

Recommended tool count per agent:

- Aim for 4 to 5 tools.
- 18+ tools significantly degrades selection accuracy.

Fix tool overload by:

- Splitting into role-specific agents.
- Consolidating related actions only when the abstraction stays clear.
- Improving descriptions after tool count is reasonable.

Exam cue:

- If the agent has 22 tools and picks the wrong one, the best fix is architecture: split into role-specific agents.
- If there are few tools but the agent ignores the right MCP tool, improve the tool description.

## MCP Tool Descriptions

Sparse descriptions cause agents to choose familiar built-in tools like Bash.

Good MCP descriptions include:

- What the tool is for.
- What input it expects.
- What it returns.
- Why it is better than alternatives.
- Pagination behavior.
- Error behavior.

Example:

```text
query_database executes read-only Snowflake SQL and returns typed, paginated JSON rows.
Use this instead of shelling out to the Snowflake CLI because it preserves column types,
limits output size, and returns structured errors for permission and timeout failures.
```

## Structured Errors

Never encode an access failure as an empty success result.

Bad:

```json
{ "data": [], "status": "ok" }
```

when the API key expired.

Good:

```json
{
  "isError": true,
  "error": {
    "type": "authentication_failed",
    "message": "Pricing API key expired",
    "retryable": false
  }
}
```

Exam rule:

- Empty success means "I looked and found nothing."
- Structured error means "I could not look."
- The agent cannot infer the difference if the tool hides it.

## Grep vs Glob vs Read

Use the cheapest discovery tool first.

| Need | Tool |
| --- | --- |
| Find text inside files | Grep |
| Find files by path pattern | Glob |
| Inspect selected file content | Read |

Exam cue:

- Table name reference: Grep.
- Migration files by directory pattern: Glob.
- Reading all files up front: context anti-pattern.

## Schema Design

Required fields pressure the model to fabricate when source data is absent.

If a field may be absent:

- Make it optional or nullable.
- Represent absence explicitly as `null`.
- Validate citations or source spans where possible.

Bad schema:

```json
{
  "department": { "type": "string" }
}
```

when many documents do not include department.

Better schema:

```json
{
  "department": {
    "type": ["string", "null"],
    "description": "Department named in the source document, or null if absent."
  }
}
```

## Retry Strategy

Naive retries are weak:

```text
same document + same prompt
```

Better retry:

```text
original document
failed extraction
specific validation error
instruction to correct only the error
```

Retry when:

- Arithmetic mismatch.
- Format mismatch.
- Field placed in wrong location.
- Schema violation that source text can resolve.

Do not retry when:

- Information is absent from source.
- Tool access failed permanently.
- Human judgment is required.

## Long Document Extraction

For long documents:

1. Split into sections.
2. Extract each section with focused prompts.
3. Integrate cross-section output.
4. Validate consistency.
5. Retry only fixable validation errors.

Exam cue:

- "50-page contract fits in context but misses later terms" -> attention dilution, not context window size.

## Provenance in Structured Output

Reliable extraction should often include:

- Value.
- Source quote or span.
- Page/section.
- Confidence if calibrated.
- Validation status.

But do not use confidence as a substitute for provenance.

## D2/D4 Practice Cues

- "Agent ignores MCP tool" -> check description unless tool is unavailable.
- "Too many tools" -> split role-specific agents.
- "Expired key returns empty array" -> structured error with `isError`.
- "Required fields get fabricated" -> make fields nullable.
- "Retry marginally improves" -> add validation error feedback.
- "Read everything" -> wrong; use Grep/Glob first.


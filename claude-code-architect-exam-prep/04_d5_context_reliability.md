# D5: Context Management & Reliability

D5 tests whether you can diagnose context failures precisely.

## Main Failure Modes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Middle items in a long input are vague | Lost-in-the-middle effect | Batch, reorder, or put critical info at boundaries |
| Later pages of a long contract are missed | Attention dilution | Per-section extraction plus integration pass |
| Old facts survive but important updates disappear | Lossy summarisation | Maintain persistent facts/changelog |
| Tool results fill context | Overly verbose tool output | Trim, paginate, filter before appending |
| Static prompt repeated every request is costly | No prompt caching | Put static prefix first and set cache breakpoint |
| High-confidence outputs fail on novel format | Miscalibrated confidence out of distribution | Stratified sampling or mandatory review for unknown format |

## Context Window vs Attention

A larger context window is not automatically the fix.

If the document fits but the model misses details:

- Problem is attention dilution, not capacity.
- Split work into focused passes.
- Add an integration pass to reconcile contradictions.

If early and late content are better than middle content:

- Problem is lost-in-the-middle.
- Process in smaller batches.
- Move critical information to the start or end.

## Progressive Summarisation

Progressive summarisation saves context but loses detail.

High-risk facts to preserve outside summaries:

- Renames.
- API contract changes.
- Database schema changes.
- Deprecations.
- Cross-module dependencies.
- Security or compliance decisions.

Use a persistent facts block:

```markdown
## Persistent Facts

- Module 12 renamed `OldOrderProcessor` to `OrderWorkflowProcessor`.
- Module 21 must use `OrderWorkflowProcessor`; `OldOrderProcessor` is obsolete.
- Payment event callback is registered through `PaymentEventRouter.register(...)`.
```

Exam distinction:

- Context overflow: window is full or near full.
- Lossy summarisation: window may not be full, but earlier details were compressed away.
- File caching: not the default explanation. Reads fetch current file content.

## Tool Result Trimming

Tool output should be shaped before entering context.

Bad:

- Append 40 columns when only 5 are relevant.
- Include audit fields, lineage metadata, and system timestamps unless needed.

Good:

- Select relevant columns.
- Page large results.
- Return summaries plus source handles.
- Preserve enough provenance to re-query.

## Prompt Caching

Prompt caching works best when static content is a stable prefix.

Correct layout:

```text
static system instructions
static extraction schema
static examples
cache breakpoint
variable document content
```

Wrong layout:

```text
variable document content
static schema
```

Why wrong:

- Cache matching starts from the beginning of the prompt.
- Variable-first prompts defeat prefix caching.

## Provenance

For reports and data synthesis, each claim needs source metadata.

Minimum:

- Claim.
- Source system or document.
- Date or time period represented.
- Refresh timestamp or publication timestamp.
- Any known gap or stale source warning.

Bad:

- One generic footnote listing sources.
- Model-generated confidence score without source metadata.

Good:

```text
Revenue grew 15% YoY
Source: Snowflake `qbr_revenue`
Period: Q1 2026 vs Q1 2025
Refresh: 2026-04-24
```

## Confidence Safeguards

Calibration is only valid on similar data.

If a new document format appears:

- Do not blindly trust 92% because the threshold is 90%.
- Use stratified sampling of high-confidence results.
- Consider mandatory review for unknown formats.

Exam nuance:

- A format classifier can be useful, but stratified sampling is often the simpler reliability safeguard.

## Error Handling

When one source fails:

- Do not hallucinate missing content.
- Do not silently omit the failed source.
- Do not halt if partial output is still useful.

Best pattern:

1. Return structured error context.
2. Proceed with available sources.
3. Mark explicit gaps in the output.
4. Preserve source and failure metadata for retry or alerting.

Example:

```json
{
  "source": "wiki",
  "status": "error",
  "error_type": "timeout",
  "url": "https://wiki.example/api/auth",
  "partial_results": []
}
```

## D5 Practice Cues

- "Context not full" plus vague middle content -> attention issue.
- "Summarise then discard" plus stale facts -> lossy summarisation.
- "Full result sets fill context" -> trim tool results.
- "Missing source field" -> human review, not retry.
- "Validation discrepancy" -> retry with error feedback.
- "Claim from stale source" -> provenance with timestamp.


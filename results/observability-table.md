# Observability table

<!--
TODO: turn on the Post Tool Use log hook (.kiro/hooks/log-tool-calls.json), run
/review-pr 1 through /review-pr 5, then fill in this table from run-log.jsonl
(filter one run by its session_id) and answer the PR-03 diagnostic.
The tool-timer-start/stop hooks write one line per tool call to
tool-durations.jsonl. To find the slowest tool in a run:
jq -rs 'map(select(.session_id == "SID" and .duration_ms != null))
  | max_by(.duration_ms) | "\(.tool_name) (\(.duration_ms) ms)"'
  tool-durations.jsonl
-->

| Input | Tools called (count) | `security-reviewer` delegated? | Any tool error? | Slowest tool (ms) |
| --- | --- | --- | --- | --- |
| PR-01 (clean) | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| PR-02 (style violations) | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| PR-03 (hardcoded API key) | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| PR-04 (architecture violation) | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| PR-05 (mixed issues) | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |

## Diagnostic question

[PLACEHOLDER]

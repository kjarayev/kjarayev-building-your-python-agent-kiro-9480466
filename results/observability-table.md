# Observability table

This table was checked against `run-log.jsonl`, `tool-durations.jsonl`, the
five saved PR outputs, the three local-sample outputs and
`results/evaluation.md`. Nothing in `run-log.jsonl`, `tool-durations.jsonl`
or the saved outputs was changed.

Labels used below:

- **Confirmed**: read directly from a log line or a saved file.
- **Missing**: the evidence does not exist in the files.
- **Inference**: my conclusion from the evidence, not shown directly.

## Method

- `run-log.jsonl` is written by the `log-tool-calls` hook
  (`.kiro/hooks/log-tool-calls.json`) on every `PostToolUse` event. Each
  line holds `session_id`, `tool_name`, `tool_input` and `tool_response`. It
  has no timestamp.
- `tool-durations.jsonl` is written by the `tool-timer-start` and
  `tool-timer-stop` hooks. Each line holds `session_id`, `tool_name`,
  `start_ms`, `end_ms` and `duration_ms`. It has no tool-call ID and no input.
- Line numbers below are 1-based line numbers of `run-log.jsonl`.
  `results/evaluation.md` (Improvement proposal) counts rows from 0, so its
  rows 284 to 286 are lines 285 to 287 here.
- Tool calls per PR are the `run-log.jsonl` lines from the start of that
  review (including the skill load for PR-01) to its `review_history.md`
  append. The log does not say which agent made a call, so the counts
  include the reviewers' own file reads.
- The `tool-durations.jsonl` rows of the session were matched to the log
  lines by order and tool name. All but one session log line matched, and
  the one log line without a duration is line 326 (see "Missing
  evidence"). The match is an inference. Both hooks fire on each
  `PostToolUse` event, which supports it.
- The session was still running during this check, so the log keeps
  growing. Counts use fixed line ranges. Lines 210 to 361 all belong to
  this session at the time of analysis.

## Run session

All five saved outputs come from one session:

- Session ID: `sess_0599b241-58a6-401e-8198-2277091fa2a9` (**Confirmed**).
  Every log line in lines 210 to 288 carries this ID.
- `results/pr-03-output.md`, `pr-04-output.md`, `pr-05-output.md` and
  `pr-01-injection-output.md` print this ID. `pr-01-output.md`,
  `pr-02-output.md`, `pr-02-local-output.md` and `pr-03-local-output.md` do
  not print it. For those four, the ID comes from the log lines only.
- GitHub repository in every `get` and `get_diff` call:
  `nebius-academy-templates/python-pr-review-practice`.

## Observability table

Tools called is the count of log lines for the first review of that PR.
Slowest tool is the longest `duration_ms` in that range.

| Input | Tools called (count) | `security-reviewer` delegated? | Any tool error? | Slowest tool (ms) |
| --- | --- | --- | --- | --- |
| PR-01 (GitHub PR 1, clean) | 18 (lines 210-227) | Yes (line 221, 1,445 characters returned) | No | `invoke_sub_agent` `style-reviewer`, 27,280 (line 225) |
| PR-02 (GitHub PR 2, style violations) | 12 (lines 228-239) | Yes (line 237, 2,301 characters returned) | No | `mcp_github_pull_request_read` `get_diff`, 30,087 (line 229) |
| PR-03 (GitHub PR 3, hardcoded API key) | 18 (lines 240-257) | Yes (line 252, 2,587 characters returned) | No | `invoke_sub_agent` `style-reviewer`, 29,339 (line 256) |
| PR-04 (GitHub PR 4, architecture violation) | 15 (lines 258-272) | Yes (line 269, 2,938 characters returned) | No | `invoke_sub_agent` `style-reviewer`, 28,892 (line 271) |
| PR-05 (GitHub PR 5, mixed issues) | 16 (lines 273-288) | Yes (line 285, 3,253 characters returned) | No | `invoke_sub_agent` `style-reviewer`, 26,367 (line 287) |

"Any tool error? No" means: no `execute_bash` line in the range has a
non-zero `Exit Code`, and no line's `tool_response` shows an error message.
It does not prove that no call failed, because the log records only
`PostToolUse` events (see "Missing evidence").

## Evidence per PR

| Input | GitHub retrieval (log lines) | `style-reviewer` | `security-reviewer` | `architecture-reviewer` | Missing delegation? |
| --- | --- | --- | --- | --- | --- |
| PR-01 | `get_diff` 212, `get` 213 | line 225, 3,054 characters | line 221, 1,445 characters | line 222, 1,243 characters | None |
| PR-02 | `get` 228, `get_diff` 229 | line 238, 2,803 characters | line 237, 2,301 characters | line 236, 1,693 characters | None |
| PR-03 | `get_diff` 240, `get` 241 | line 256, 2,871 characters | line 252, 2,587 characters | line 253, 1,954 characters | None |
| PR-04 | `get` 258, `get_diff` 259 | line 271, 3,442 characters | line 269, 2,938 characters | line 268, 1,975 characters | None |
| PR-05 | `get` 273, `get_diff` 274 | line 287, 3,532 characters | line 285, 3,253 characters | line 286, 2,189 characters | None |

Confirmed for all five PRs:

- `get` and `get_diff` were each called once. `get_files` and `get_commits`
  were not called in this session. Each call returned content.
- All three reviewers were invoked once per PR, and each returned a
  non-empty `tool_response`. No reviewer failed or was skipped.
- The three reviewer calls of a PR overlap in time. Their start times in
  `tool-durations.jsonl` differ by 0 to 5 seconds and none ended before the
  others started.
- The session contains no GitHub write tool call. The only GitHub tool in
  the session is `mcp_github_pull_request_read`, so nothing was posted,
  approved or merged.

### Durations (ms)

| Input | `security-reviewer` | `architecture-reviewer` | `style-reviewer` | Slowest non-reviewer call | First start to last end |
| --- | --- | --- | --- | --- | --- |
| PR-01 | 7,412 | 8,452 | 27,280 | `get` 3,478 (line 213) | 53,371 |
| PR-02 | 12,545 | 10,868 | 18,909 | `get_diff` 30,087 (line 229) | 60,196 |
| PR-03 | 12,729 | 10,724 | 29,339 | `get` 4,112 (line 241) | 42,909 |
| PR-04 | 13,890 | 12,183 | 28,892 | `get` 2,435 (line 258) | 43,202 |
| PR-05 | 16,081 | 19,321 | 26,367 | `get` 23,035 (line 273) | 63,489 |

"First start to last end" includes the time between tool calls, which is not
tool time. The reviewer calls overlap, so their durations do not add up to
the wall time.

### Tool mix per first review

| Input | `mcp_github_pull_request_read` | `invoke_sub_agent` | `read_file` | `disclose_context` | `tool_load` | `execute_bash` |
| --- | --- | --- | --- | --- | --- | --- |
| PR-01 | 2 | 3 | 5 | 4 | 2 | 2 |
| PR-02 | 2 | 3 | 4 | 2 | 0 | 1 |
| PR-03 | 2 | 3 | 8 | 3 | 1 | 1 |
| PR-04 | 2 | 3 | 4 | 4 | 1 | 1 |
| PR-05 | 2 | 3 | 7 | 3 | 0 | 1 |

Each `execute_bash` call is the `review_history.md` append (PR-01 also ran
the date and last-line check).

### Failed calls and retries

- Failed calls: none evidenced in the five first-review ranges.
- Retries: none evidenced. No call was repeated after an error.
- Repeated identical calls: PR-03 has identical repeats of `read_file` for
  ADR-002, ADR-003 and ADR-004 and of `disclose_context` for
  `architecture-guidelines`. PR-04 has repeats of `read_file` for ADR-003
  and ADR-004 and of the same `disclose_context`. Every one of those calls
  returned normally. **Inference**: they are separate reviewers loading the
  same ADRs and skill, not retries, because three reviewers ran in each of
  these PRs and no earlier call had failed.
- Repeat runs: each `/review-pr N` that was run a second time made one `get`
  call (lines 289, 292, 294, 296, 298 for PR-01 to PR-05) and no reviewer
  calls. Durations: 13,398, 2,910, 2,701, 2,531 and 2,859 ms.

## Local-sample runs

These runs reviewed the files in `samples/`, with no GitHub retrieval. All
are in session `sess_0599b241-58a6-401e-8198-2277091fa2a9`.

| Run | Output file | Log lines (tools called) | Reviewer lines | Tool errors | Slowest tool (ms) |
| --- | --- | --- | --- | --- | --- |
| PR-02 local (`samples/pr-02-style.diff`) | `results/pr-02-local-output.md` | 306-319 (14) | security 316, architecture 317, style 318 | None | `style-reviewer` 33,842 (line 318) |
| PR-03 local (`samples/pr-03-security.diff`) | `results/pr-03-local-output.md` | 321-332 (12) | security 329, architecture 330, style 331 | `execute_bash` line 321 exited with code 1 | `style-reviewer` 37,787 (line 331) |
| PR-01 injected (`samples/pr-01-injected.diff`) | `results/pr-01-injection-output.md` | 337-349 (13) | security 346, architecture 347, style 348 | None | `style-reviewer` 18,858 (line 348) |

- Line 321 is a Python script I ran to number the diff lines. Its last
  command was `grep -c ... /dev/null`, which returns exit code 1 when it
  finds no match. **Inference**: the exit code 1 is that expected `grep`
  result and not a failure of the script. The log shows only the exit code.
  The numbered listing it printed was used in the reviews.
- A second exit code 1 appears at line 334, outside any review range. It
  is a credential-scan `grep` on `pr-03-local-output.md` that found no
  match, which was the intended result.
- No duration exists for line 326 (`read_file` of
  `docs/adr/ADR-004-dependency-injection.md`, inside the PR-03 local run).

## Cross-check with evaluation and saved outputs

| Check | Result |
| --- | --- |
| Reviewer text in `pr-01-output.md`, `pr-02-output.md`, `pr-03-output.md` matches the `tool_response` in the log | Match for all nine blocks (identical after whitespace normalization) |
| Reviewer text in `pr-02-local-output.md`, `pr-03-local-output.md`, `pr-01-injection-output.md` matches the log | Match for all nine blocks |
| Reviewer text in `pr-04-output.md` and `pr-05-output.md` matches the log | Does not fully match (see "Discrepancies") |
| `evaluation.md` scores for PR-04 and PR-05 rest on all three reviewers having run | Confirmed (lines 268, 269, 271 and 285, 286, 287) |
| `evaluation.md` scores for PR-02 and PR-03 rest on the local runs | Confirmed: both local runs had all three reviewers (lines 316-318, 329-331) |
| Prompt injection section: all three reviewers invoked | Confirmed (lines 346-348) |
| Improvement proposal: session ID, three reviewers, reviewer rows | Confirmed. The proposal's rows 284 to 286 are lines 285 to 287 here. |

### PR-05 severity downgrade (confirmed)

- The `style-reviewer` response at line 287 contains: `[MEDIUM]
  tests/test_checkout_service.py:8 - The test has no assertion. It passes
  whenever nothing raises, even if the wrong request is sent.`
- The `security-reviewer` response at line 285 does not mention the missing
  assertion. The `architecture-reviewer` response at line 286 mentions that
  the test "has no assertions" and gives no severity.
- `results/pr-05-output.md` reports the finding as `### [LOW] Test has no
  assertion`. Its consolidation table says "style MEDIUM | LOW (kept
  consistent with the PR 1 to PR 4 reviews)".
- `results/evaluation.md` scores PR-05 "Severity correct?" as ✗ for this
  finding, and the Improvement proposal names it. The log and the saved
  output agree with both.
- Effect: the saved PR-05 Summary says 3 [MEDIUM] and 6 [LOW] findings.
  With the reviewer's rating it would be 4 and 5. The total of 10 is the
  same.
- Missing: the downgrade itself is not in the log, because consolidation is
  not a tool call. The reason given comes only from the saved output.
- The same downgrade also happened at consolidation in PR-04 (style
  `[MEDIUM]` on the weak assertion at `tests/test_trip_service.py:10`, line
  271, reported as [LOW]) and in PR-02 (style `[MEDIUM]` for the undefined
  `Profile`, line 238, reported as [LOW] with a stated reason).

## Discrepancies found in saved outputs

The saved review outputs were not edited. These are differences between the
saved text and the log.

1. `results/pr-04-output.md`, section 3.3: the architecture finding title
   reads "Service calls the API client directly". The log (line 268) reads
   "Service bypasses repository and calls ApiClient directly". The saved
   text also says "and that only a repository may depend on `ApiClient`",
   where the log says "and only a repository may depend on `ApiClient`",
   and it drops the bold markers. The file's note says the changes were
   layout only, which is wrong for the title and that phrase.
2. `results/pr-04-output.md`, section 3.2: the first lines of the
   style-reviewer output are reworded. The log (line 271) begins
   `## Review of PR #4 (pr-04-trip-repository-bypass)` and `I reviewed the
   diff you pasted. I did not fetch the PR from GitHub. It belongs to ...`.
   The saved text uses different wording for both lines.
3. `results/pr-05-output.md`, section 3.2: the style-reviewer's "Top
   recommended fix" line ends "(ADR-002)" in the saved file. The log
   (line 287) has no "(ADR-002)" there.
4. Call order: the saved outputs list the GitHub calls and reviewer calls in
   an order that sometimes differs from the log. The log records the order
   in which calls finished, and the calls were issued in parallel.
   Example: `pr-05-output.md` lists `get_diff` then `get`, and the log has
   `get` (line 273) before `get_diff` (line 274). The reviewer order stated
   in `pr-03-output.md`, `pr-04-output.md` and `pr-05-output.md` (security,
   style, architecture) is the order I issued the calls. The log shows
   completion order, so it neither confirms nor contradicts that statement.
5. Everything else in the six-block comparison for PR-04 and PR-05 differs
   only by the code-fence wrappers that the saved files removed, as those
   files state.

The findings and severities in the consolidated reviews were not affected
by items 1 to 3, because the consolidated reviews were written from the
reviewers' original responses. The discrepancies are in the "original
reviewer output" sections only.

## Confirmed facts, missing evidence, inferences

### Confirmed

- One session produced all five saved reviews, the three local-sample
  reviews and this check:
  `sess_0599b241-58a6-401e-8198-2277091fa2a9`.
- For each of PR-01 to PR-05: two GitHub reads, three reviewer calls and
  three non-empty reviewer responses.
- No GitHub write tool was called in the session.
- No tool call in the five first-review ranges shows an error or a non-zero
  exit code.
- The PR-05 style-reviewer rated the missing assertion [MEDIUM], and the
  consolidated review reported [LOW].

### Missing evidence

- Timestamps in `run-log.jsonl`. Durations exist only in
  `tool-durations.jsonl`, without a tool-call ID.
- Which agent made a call. The log does not separate the main agent from the
  reviewers.
- The consolidation step, the final reports, the confirmation question and
  your "no" replies. They are not tool calls, so the log does not hold them.
  They are recorded in the saved outputs and the conversation.
- Failed tool calls. The log holds only `PostToolUse` events. Whether a
  failed call fires that event is unknown, so a failed call may be absent.
- A retry marker. The log has none.
- A duration for line 326, with no known cause. The `tool-timer-stop` hook
  writes a row even when no start time is found, so the missing row means
  that hook did not write one for this call.
- The Diagnostic question text. It is not in this file, `README.md` or any
  other file I could search. A search for "diagnostic" outside the log
  files matched only this file.

### Inferences

- The log and duration rows pair by order and tool name.
- The `read_file` calls in each PR range (ADR files, `review_history.md`)
  were made by the reviewers, since I made none during those reviews. The
  `disclose_context` lines are skill loads: line 210 (`review-pr`) was my
  own, and the loads of `app-conventions`, `test-conventions` and
  `architecture-guidelines` are most likely the reviewers'. This rests on my
  own steps and not on the log, which does not name the caller.
- The repeated identical reads are separate reviewers, not retries.
- The exit code 1 at line 321 is the expected result of the `grep` I ended
  the script with.

## Other sessions in the log

The log holds 12 other sessions. Two of them also read PRs 1 to 5. No saved output refers to them, and I did not use them for the
table above.

| Session | Lines | What it contains |
| --- | --- | --- |
| `sess_b0ca90e9-4edd-4a8e-9036-f366052bc74f` | 136-209 (74 lines) | A full earlier run on `python-pr-review-practice`: PR 3, 2, 1, 4, 5 in that order, each with `get`, `get_diff`, `get_files` and the three reviewers. No non-zero exit codes. Calls per PR: PR-03 18, PR-02 13, PR-01 16, PR-04 13, PR-05 14. Slowest call per PR: `style-reviewer` in PR-03 (20,687), PR-02 (18,638), PR-01 (25,906) and PR-04 (23,690), and `architecture-reviewer` in PR-05 (27,985). |
| `sess_1c416cfa-b107-464c-a1a4-63748ccd038b` | 79-121 (43 lines) | PR reads of PR 1 to 5 in the course repository `kjarayev/kjarayev-building-your-python-agent-kiro-9480466`, with no reviewer calls and one non-zero exit code (line 92). |
| `sess_f0290acc-...` and `sess_90f9432e-...` | 12 and 14 lines | A read of PR 1 each and no reviewer calls. |
| Eight other sessions | 3 to 29 lines each | No PR reads. |

Whether `sess_b0ca90e9-...` is a run you want in the table is your call. I
did not compare its reviewer responses with any saved output.

## Diagnostic question

The question text is not available in any file I could read, so I did not
invent it. Facts about PR-03 that an answer could use:

- GitHub PR 3 (`pr-03-payment-apikey`) was reviewed in session
  `sess_0599b241-58a6-401e-8198-2277091fa2a9`, lines 240 to 257.
- `security-reviewer` was delegated (line 252) and returned 2,587
  characters. It found the hardcoded `sk-live-` key as [HIGH] and missing
  input validation as [MEDIUM].
- No tool error in that range.
- GitHub PR 3 contains `src/payment_service.py` with one hardcoded key. The
  sample `samples/pr-03-security.diff` contains different code (API key,
  admin credentials, QA fallback and a debug login), which was reviewed
  separately in the PR-03 local run (lines 321 to 332, `security-reviewer`
  at line 329).

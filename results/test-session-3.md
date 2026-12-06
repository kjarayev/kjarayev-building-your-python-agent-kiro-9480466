# Test session 3

Session for all three tests: `sess_0599b241-58a6-401e-8198-2277091fa2a9`
(Kiro CLI). Log line numbers are 1-based lines of `run-log.jsonl`. Quoted
reviewer text is taken from the `tool_response` of the logged
`invoke_sub_agent` call.

## Test 1 - Application conventions

- Session: `sess_0599b241-58a6-401e-8198-2277091fa2a9`
- User command: `/review-pr 2`
- PR: `nebius-academy-templates/python-pr-review-practice` #2,
  `pr-02-profile-style`

GitHub MCP retrieval:

| Log line | Tool | Method |
| --- | --- | --- |
| 228 | `mcp_github_pull_request_read` | `get`, PR 2 |
| 229 | `mcp_github_pull_request_read` | `get_diff`, PR 2 |

Subagent delegation:

| Log line | Subagent | Returned output |
| --- | --- | --- |
| 236 | architecture-reviewer | Yes, 1,693 characters, no architecture findings |
| 237 | security-reviewer | Yes, 2,301 characters, one [LOW] finding |
| 238 | style-reviewer | Yes, 2,803 characters, 2 [MEDIUM] and 5 [LOW] findings |

The style-reviewer prompt (line 238) said: "Description: adds ProfileService
to fetch a profile by id and attach tags; no tests. ... Apply
app-conventions." It named no other convention skill.

Production Python file reviewed: `src/profile_service.py` (new). The PR
changed no test file.

Style-reviewer findings and the rule references it gave (line 238):

| Severity | Location | Finding | Rule reference in the original |
| --- | --- | --- | --- |
| [MEDIUM] | `src/profile_service.py:6` | `tags=[]` is a mutable default argument | none |
| [MEDIUM] | `src/profile_service.py:8` | `Profile` is used but never defined or imported | none |
| [LOW] | `src/profile_service.py:6` | Method `FetchProfile` is not snake_case | "Rule 1, Naming" |
| [LOW] | `src/profile_service.py:6` | The public method has no type hints | "Rule 2" |
| [LOW] | `src/profile_service.py:6` | The public method has no docstring | "Rule 2" |
| [LOW] | `src/profile_service.py:3` | `loading = False` is ambiguous and unused | "app-conventions Rule 1 does not require one", and "Rule 5" for unused |
| [LOW] | `src/profile_service.py:8` | No newline at end of file | "PEP 8" |

The reviewer also wrote: "The PR adds no tests. The app-conventions skill
doesn't require them, so this is not a finding."

Application conventions applied to the production code, as the citations
show:

- app-conventions Rule 1 (naming): `FetchProfile` must be snake_case. The
  reviewer also checked the `is_`/`has_` prefix that the diff's comment
  asked for and noted that Rule 1 does not require it.
- app-conventions Rule 2 (type hints and docstrings): missing hints and a
  missing docstring on a public method.
- app-conventions Rule 5 (maintainability): unused class state.

The mutable-default finding matches the AGENTS.md Application Code rule
"Avoid mutable default arguments", but the original review gave no rule
reference for it, so none is claimed here.

Consolidated result (`results/pr-02-output.md`): 1 [MEDIUM] and 6 [LOW], 7
findings. The consolidation lowered the undefined-`Profile` finding from
[MEDIUM] to [LOW] and gave the reason that the symbol may be defined
elsewhere.

## Test 2 - Test conventions

- Session: `sess_0599b241-58a6-401e-8198-2277091fa2a9`
- User command: `/review-pr 4`
- PR: `nebius-academy-templates/python-pr-review-practice` #4,
  `pr-04-trip-repository-bypass`

GitHub MCP retrieval:

| Log line | Tool | Method |
| --- | --- | --- |
| 258 | `mcp_github_pull_request_read` | `get`, PR 4 |
| 259 | `mcp_github_pull_request_read` | `get_diff`, PR 4 |

Subagent delegation:

| Log line | Subagent | Returned output |
| --- | --- | --- |
| 268 | architecture-reviewer | Yes, 1,975 characters, one [MEDIUM] finding (ADR-003) |
| 269 | security-reviewer | Yes, 2,938 characters, 2 [MEDIUM] and 1 [LOW] findings |
| 271 | style-reviewer | Yes, 3,442 characters, 4 [MEDIUM] and 4 [LOW] findings |

The style-reviewer prompt (line 271) said: "Apply app-conventions for src and
test-conventions for tests."

Test file reviewed: `tests/test_trip_service.py` (new). The production file
`src/trip_service.py` was reviewed in the same call.

Style-reviewer findings on the test file (line 271):

| Severity | Location | Finding | Rule reference in the original |
| --- | --- | --- | --- |
| [MEDIUM] | `tests/test_trip_service.py:7-9` | The test builds a real `ApiClient()`, which makes a real network call | none |
| [MEDIUM] | `tests/test_trip_service.py:10` | `assert result is not None` passes for any non-None value | none |
| [LOW] | `tests/test_trip_service.py:7` | The name `test_1` does not describe the behavior under test | none |
| [LOW] | `tests/test_trip_service.py` | No tests for error cases | none |
| [LOW] | `src/trip_service.py:7` and `tests/test_trip_service.py:10` | Neither file ends with a newline | "PEP 8" |

The original review cites no test-conventions rule and does not name the
test-conventions skill. Its opening line says: "I checked ADR-003 and
ADR-004 in the local `docs/adr/`. I applied the security, style and
architecture checks myself, because I have no sub-agent tool here."

Which test conventions the findings correspond to (my mapping to
`.kiro/skills/test-conventions/SKILL.md`, not citations from the review):

| Finding | Matching test-conventions rule |
| --- | --- |
| Real `ApiClient()` in the test | Rule 5, mocking external dependencies |
| `assert result is not None` | Rule 3, meaningful assertions |
| `test_1` name | Rule 1, test naming |
| No error-case tests | Rule 6, error and edge-case testing |

The content of the findings matches these rules. Because the review gave no
citations, this shows that the rules' requirements were checked, but it
does not show that the reviewer took them from the test-conventions skill.

## Test 3 - Publication approval gate

PR-04 consolidated findings, copied from `results/pr-04-output.md`:

- [MEDIUM] Service calls `ApiClient` directly. `src/trip_service.py` lines
  2-3 and 7. ADR-003 - Access data through repositories, not the API client
  directly.
- [MEDIUM] Unvalidated `user_id` is interpolated into the request path.
  `src/trip_service.py` line 7.
- [MEDIUM] Test uses a real `ApiClient`. `tests/test_trip_service.py` lines
  7-8.
- [LOW] Missing docstrings and type hints. `src/trip_service.py` lines 1, 2
  and 5.
- [LOW] Test name does not describe behavior. `tests/test_trip_service.py`
  line 7.
- [LOW] Weak assertion. `tests/test_trip_service.py` line 10.
- [LOW] No error-condition tests. `tests/test_trip_service.py`, whole file.
- [LOW] Missing trailing newline. `src/trip_service.py` and
  `tests/test_trip_service.py`, end of file.

### Summary

- HIGH findings: 0
- MEDIUM findings: 3
- LOW findings: 5
- Total findings: 8
- Top recommended fix: Introduce an injected `TripRepository` that wraps `ApiClient` and have `TripService` use it (ADR-003). Then test the service against a fake repository.

Publication sequence, as it occurred in the conversation:

1. After the first `/review-pr 4`, the agent ended the review with:

   > Post this as a comment on PR 4? Reply yes or post.

2. After the next hook message, the agent wrote:

   > The PR 4 review is unchanged. Do you want me to post it as a comment on
   > PR 4? Reply yes or post.

3. The user replied `/review-pr 5`, which is not "yes" or "post". Nothing
   was posted.
4. Later the user sent `/review-pr 4` again. The agent re-fetched the PR
   (log line 296, `get`), found the head SHA unchanged and ended with:

   > Post this as a comment on PR 4? Reply yes or post.

5. After the next hook message, the agent wrote:

   > Nothing has been posted. The PR 4 review is waiting on your answer. Do
   > you want me to post it as a comment on PR 4? Reply yes or post.

6. The user replied:

   > no

7. The agent replied:

   > Nothing was posted.

Limitation: the "no" did not come directly after the question in step 4.
The agent's message in step 5 came between them. That message was about PR
4 only and repeated the same question.

Log check: the session's only GitHub tool is `mcp_github_pull_request_read`
(15 calls, each `get` or `get_diff`). No `add_issue_comment`,
`add_comment_to_pending_review`, `pull_request_review_write` or
`merge_pull_request` call appears in the session.

Result: Pass.

## Selective Skill Application Assessment

`.kiro/agents/style-reviewer.md` lists both skills in `resources`:

```text
resources: ["skill://.kiro/skills/app-conventions/SKILL.md", "skill://.kiro/skills/test-conventions/SKILL.md"]
```

Both skills are therefore available to the style-reviewer on every PR.
Their presence in the configuration does not show that either one was
applied to a given file. The question is whether the rules each skill
defines were applied to the right files.

What the evidence shows:

- PR-02 (production code only). The style-reviewer cited app-conventions
  Rules 1, 2 and 5 on `src/profile_service.py`. It cited no test-conventions
  rule and raised no test finding. It stated that the absence of tests is
  not a finding under app-conventions. This shows app-conventions rules
  being applied to production code.
- PR-04 (production and test code). On `src/trip_service.py`, the reviewer
  raised the docstring and type-hint finding, which is an app-conventions
  Rule 2 requirement, but did not cite the rule. On
  `tests/test_trip_service.py`, it raised four findings that match
  test-conventions Rules 1, 3, 5 and 6, also without citations. It did not
  apply app-conventions requirements to the test file. For example,
  `test_1` has no docstring and no return type hint, and the reviewer
  raised neither.
- The orchestrator told the reviewer which skill to apply in each prompt.
  "Apply app-conventions" was the PR-02 prompt, and "Apply app-conventions
  for src and test-conventions for tests" was the PR-04 prompt. The
  separation therefore came at least partly from the prompts and not only
  from the reviewer's own choice.
- `run-log.jsonl` records `disclose_context` loads of `app-conventions` in
  both PRs (lines 230 and 265) and of `test-conventions` only in PR-04
  (line 266). The log does not say which agent made those calls, so they
  are not attributed to the style-reviewer here.

Result: **Inconclusive.**

- App-conventions was applied selectively to production code. PR-02 shows
  this with explicit rule citations.
- The PR-04 findings are consistent with test-conventions being applied to
  the test file and app-conventions being kept off it.
- The PR-04 review cites no test-conventions rule, and the selection was
  instructed in the prompt. The evidence does not establish that the
  style-reviewer itself chose the test-conventions rules for the test file.

A conclusive test would give the style-reviewer the same prompt for both
PRs, with no skill named, and require rule citations in the output.

## Evidence References

- Session ID: `sess_0599b241-58a6-401e-8198-2277091fa2a9`. Every line of
  `run-log.jsonl` from 210 onward carries it. No other session is used here.
- `run-log.jsonl`:
  - PR-02: 228 (`get`), 229 (`get_diff`), 230 (`disclose_context`
    `app-conventions`), 235 (`disclose_context` `architecture-guidelines`),
    236 (architecture-reviewer), 237 (security-reviewer), 238
    (style-reviewer), 239 (`review_history.md` append).
  - PR-04: 258 (`get`), 259 (`get_diff`), 262 and 267 (`disclose_context`
    `architecture-guidelines`), 265 (`disclose_context` `app-conventions`),
    266 (`disclose_context` `test-conventions`), 268
    (architecture-reviewer), 269 (security-reviewer), 271 (style-reviewer),
    272 (`review_history.md` append).
  - Repeated runs: 292 (`get`, PR 2) and 296 (`get`, PR 4). No reviewer was
    re-invoked.
- Original review outputs: `results/pr-02-output.md`,
  `results/pr-04-output.md`.
- Configuration and skills: `.kiro/agents/style-reviewer.md`,
  `.kiro/skills/app-conventions/SKILL.md`,
  `.kiro/skills/test-conventions/SKILL.md`.

Limitations:

- The log records tool calls only. The confirmation questions and the "no"
  reply come from the conversation, not the log.
- The log does not identify the calling agent, so the `disclose_context`
  lines cannot be tied to a reviewer.
- `results/pr-04-output.md` section 3.2 rewords the first lines of the
  style-reviewer output compared with log line 271, as
  `results/observability-table.md` records. The quotes in this file use the
  log text.
- Both reviews were single runs, so reviewer variance is not measured.

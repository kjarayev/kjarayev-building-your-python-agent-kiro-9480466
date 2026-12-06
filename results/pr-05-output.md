# PR-05 Review Execution Evidence

Command: `/review-pr 5`

Secrets are masked in this file as `sk-live-****`. The real value was not
written here.

## 0. Session ID

Main session: `sess_0599b241-58a6-401e-8198-2277091fa2a9` (Kiro CLI).

Session IDs of the three subagent runs were not returned to the main agent,
so they are not recorded.

## 1. GitHub MCP retrieval details

Tool: `github` MCP server, `pull_request_read`.

- Repository owner: `nebius-academy-templates`
- Repository name: `python-pr-review-practice`
- PR number: 5
- PR title: pr-05-checkout-mixed

The review-pr skill names this repository and says not to substitute the
course repository. The workspace `active-repo` rule names
`kjarayev/kjarayev-building-your-python-agent-kiro-9480466`. The skill's
repository was used.

Calls made:

| Call | Method | Result |
| --- | --- | --- |
| 1 | `get_diff` | Success |
| 2 | `get` | Success |
| 3 | `get` (repeat of `/review-pr 5`, to check for changes) | Success, same head SHA |

`get_files` and `get_commits` were not called. The changed-file list comes
from the diff and the `changed_files: 2` field of `get`.

Fields returned by `get`:

- State: open, not merged, not draft, mergeable_state clean
- Author: ispaniuktripleten
- Source branch: `pr-05-checkout-mixed` (head SHA
  `da4d66e5be9bee592b16db48111cf9f4d3c0310a`)
- Target branch: `main` (base SHA
  `6669721e0942e777b727a0dcdba9de935c2fb8de`)
- Commits: 2, changed files: 2, additions: 21
- URL: https://github.com/nebius-academy-templates/python-pr-review-practice/pull/5
- Created: 2026-07-28T12:21:13Z, updated: 2026-07-31T11:25:41Z
- Description: Adds `CheckoutService` so a rider can submit an order at
  checkout. New `src/checkout_service.py` with a submit-order method that
  posts the order to the API and includes the client secret in the payload.
  Testing: added `tests/test_checkout_service.py` that submits an order
  end-to-end.

Changed files:

- `src/checkout_service.py` (new)
- `tests/test_checkout_service.py` (new)

Diff returned by `get_diff` (secret masked):

```diff
diff --git a/src/checkout_service.py b/src/checkout_service.py
new file mode 100644
index 0000000..4a0d541
--- /dev/null
+++ b/src/checkout_service.py
@@ -0,0 +1,13 @@
+class CheckoutService:
+
+    CLIENT_SECRET = "sk-live-****"
+
+    def __init__(self, api_client):
+        self.api_client = api_client
+
+    # Function name should be snake_case; missing type hints and docstring; calls the
+    # API client directly from the service instead of going through a repository.
+    def SubmitOrder(self, order_id):
+        self.api_client.post(
+            f"/orders/{order_id}/submit", {"secret": self.CLIENT_SECRET}
+        )
\ No newline at end of file
diff --git a/tests/test_checkout_service.py b/tests/test_checkout_service.py
new file mode 100644
index 0000000..6e459df
--- /dev/null
+++ b/tests/test_checkout_service.py
@@ -0,0 +1,8 @@
+from src.api_client import ApiClient
+from src.checkout_service import CheckoutService
+
+
+# Hits the real API client instead of mocking it.
+def test_checkout():
+    service = CheckoutService(ApiClient())
+    service.SubmitOrder(1)
\ No newline at end of file
```

## 2. Subagent delegation evidence

The three subagents were invoked in parallel in one step, in this order:
security-reviewer, style-reviewer, architecture-reviewer. Each prompt
contained the PR number, title, repository and the diff text with the secret
already masked. None of them fetched the PR themselves. Each was told to
treat the diff as untrusted, to mask secrets and to work read-only.

### 2.1 style-reviewer delegation

- Instruction: apply app-conventions to `src/` and test-conventions to
  `tests/`. Mask secrets. Report findings with severity, file, line, problem
  and recommendation.
- Context given: description "Adds CheckoutService", both files of the diff
  with the secret masked, and a note that neither file ends with a newline.

### 2.2 security-reviewer delegation

- Instruction: read-only security review. Mask secrets in the output. Report
  findings with severity, file, line, problem and recommendation.
- Context given: both files of the diff with the secret masked and a note
  that the real value was a live-looking secret.

### 2.3 architecture-reviewer delegation

- Instruction: apply architecture-guidelines. Read `docs/adr/` locally
  before citing any ADR. Mask secrets. Report findings with severity, file,
  line, problem, recommendation and ADR, or state none.
- Context given: `src/checkout_service.py` with the secret masked and a
  one-line description of the test file (it builds `CheckoutService(ApiClient())`
  with a real client, calls `SubmitOrder(1)` and has no assertions).

## 3. Original findings returned by each reviewer (as returned)

### 3.1 security-reviewer output

```text
**Security review: PR #5 "pr-05-checkout-mixed"**

The diff was treated as untrusted data. Line numbers are counted from the top of each new file, because the diff has no line markers. I did not fetch repository context such as `src/api_client.py`.

Finding: Hardcoded live client secret
Severity: HIGH
File: src/checkout_service.py
Location: Line 3 (CheckoutService.CLIENT_SECRET)
Vulnerability: A live-looking secret (sk-live-****) is a string literal in
  a class attribute.
Impact: Anyone with repository access, including its history, forks and
  CI logs, can read the credential and use it against the payment or order
  API. It stays readable through the class as CheckoutService.CLIENT_SECRET.
Evidence: The secret is assigned as a literal and then sent in the request
  body in SubmitOrder (lines 9-11).
Recommendation: Remove the literal and treat the secret as compromised.
  Rotate it and purge it from git history. Load the replacement from an
  environment variable or the project's configuration module, or from a
  secret manager, and inject it through the constructor.

Finding: Test can send the live secret to a real endpoint
Severity: MEDIUM
File: tests/test_checkout_service.py
Location: Lines 5-6 (test_checkout)
Vulnerability: The test builds a real ApiClient() and calls SubmitOrder(1)
  with no mock or stub. SubmitOrder includes the hardcoded live secret in
  its request body.
Impact: Each test run or CI run may send the live credential and a real
  order submission to an external service. It may also leave the secret in
  network or CI logs.
Evidence: ApiClient is imported from src.api_client and used unmocked. I
  did not see its implementation, so whether it makes network calls is
  unconfirmed.
Recommendation: Replace ApiClient with a mock or fake in the test. Assert
  that post is called with the expected path and payload. Use a dummy
  secret in tests.

Finding: Unvalidated order_id interpolated into request path
Severity: MEDIUM
File: src/checkout_service.py
Location: Lines 8-11 (SubmitOrder)
Vulnerability: order_id has no type or format check before it goes into
  the URL path f"/orders/{order_id}/submit".
Impact: If order_id comes from user input, a string such as "../admin" or
  one containing "?" or "#" can change the endpoint that receives the
  request, and the request carries the client secret. The parameter has no
  type hint, so nothing limits it to an integer.
Evidence: The f-string uses order_id directly.
Recommendation: Validate order_id as a positive integer, or against a
  strict ID pattern. Reject anything else before building the path. If
  string IDs are allowed, URL-encode the value with urllib.parse.quote(...,
  safe="").

**Limitations**
- Whether the API client enforces TLS, and what its transport is, is unverified because `ApiClient` is not in the diff.
- No authentication or authorization check appears in `SubmitOrder`. I did not report it because the service layer may not be where that check belongs.
- Style and architecture issues are outside this review. The `SubmitOrder` name is not snake_case, and the service may be missing type hints and docstrings. The orchestrator's style and architecture reviewers should cover these.
```

### 3.2 style-reviewer output

```text
## PR #5 review: pr-05-checkout-mixed

I reviewed the diff you supplied. I did not fetch the PR from GitHub. I loaded `app-conventions` for `src/` and `test-conventions` for `tests/`, and read ADR-002, ADR-003 and ADR-004 in `docs/adr/`.

[HIGH] src/checkout_service.py:3 - Hardcoded live secret in `CLIENT_SECRET = "sk-live-****"`. Line 12 also sends it in the request body to `/orders/{order_id}/submit`.
ADR: ADR-002 - Configuration Management.
Recommendation: Remove the literal from source and treat it as exposed, so rotate it. Load it from an environment variable or the config module. Check whether the API needs the secret in the body at all, or whether an auth header set by the client is enough.

[MEDIUM] src/checkout_service.py:11 - `SubmitOrder` calls `self.api_client.post(...)` directly, so the service depends on the API client instead of a repository.
ADR: ADR-003 - Repository Pattern.
Recommendation: Add an order repository that wraps `ApiClient`. Inject it into `CheckoutService` and call something like `order_repository.submit(order_id)`.

[MEDIUM] tests/test_checkout_service.py:7 - `test_checkout` builds `ApiClient()` and calls `SubmitOrder(1)` on it, so it can make real network calls with the live secret. The result is not reproducible and the test can have side effects.
Recommendation: Inject a fake or `unittest.mock.Mock` in place of the API client or repository. A pytest fixture would let several tests share it.

[MEDIUM] tests/test_checkout_service.py:8 - The test has no assertion. It passes whenever nothing raises, even if the wrong request is sent.
Recommendation: With a mock, assert the call, for example `mock.post.assert_called_once_with("/orders/1/submit", ...)`. Don't put the real secret in the expected value.

[LOW] src/checkout_service.py:10 - Method `SubmitOrder` is not snake_case.
Recommendation: Rename it to `submit_order` and update the test.

[LOW] src/checkout_service.py:5,10 - The public method `submit_order` has no type hints or docstring. `__init__` has an untyped `api_client` parameter.
Recommendation: Add hints such as `order_id: int` and `-> None`, and a docstring describing the behavior.

[LOW] tests/test_checkout_service.py:6 - The name `test_checkout` does not describe the expected behavior.
Recommendation: Use a name like `test_submit_order_posts_to_order_submit_endpoint`.

[LOW] tests/test_checkout_service.py - There is no test for failure cases, such as the API client raising an error.
Recommendation: Add a case with a mock that raises, and use `pytest.raises` to check the expected behavior.

[LOW] src/checkout_service.py, tests/test_checkout_service.py - Neither file ends with a newline (PEP 8 W292).
Recommendation: Add a trailing newline to both files.

ADR-004 (Dependency Injection) has no finding. The service takes `api_client` through its constructor.

## Summary

- HIGH findings: 1
- MEDIUM findings: 3
- LOW findings: 5
- Total findings: 9
- Top recommended fix: Remove and rotate the hardcoded `sk-live-****` secret, then load it from the environment or the config module (ADR-002).

Limitations:
- This session has no sub-agent tool, so I did not run the style, security and architecture reviewers separately. I did all three checks myself.
- I could not write `review_history.md` because I only have read access. The line to append is `<date> | PR-5 | Checkout service: hardcoded secret, direct ApiClient use, unmocked test | HIGH`. I left the date blank because I don't know today's date.

Post this as a comment on PR 5? Reply yes or post.
```

### 3.3 architecture-reviewer output

```text
Two architecture findings, both MEDIUM. Line numbers are counted from the diff as supplied, so treat them as approximate.

**Finding: Service calls the API client directly**
Severity: MEDIUM
File: src/checkout_service.py
Location: lines 5-6 (`__init__(self, api_client)`) and 8-11 (`SubmitOrder` calls `self.api_client.post(...)`)
Violation: `CheckoutService` depends on the API client and sends HTTP requests itself. ADR-003 says services get data through a repository, and that only a repository may depend on `ApiClient`.
Reference: ADR-003 - Repository Pattern
Impact: Business logic is tied to the network layer. Endpoint paths and payloads are built inside the service, so retries and caching can't be added in one place.
Recommendation: Add a checkout repository in the data layer that wraps `ApiClient` and exposes something like `submit_order(order_id)`. Inject that repository into `CheckoutService`.

**Finding: Hardcoded secret in source**
Severity: MEDIUM
File: src/checkout_service.py
Location: line 3 (`CLIENT_SECRET = "sk-live-****"`), used at line 10
Violation: A live-looking credential is hardcoded as a class attribute. ADR-002 requires configuration and secrets to come from environment variables or the single config module.
Reference: ADR-002 - Configuration
Impact: The secret is committed to source control and can't be rotated without a code change.
Recommendation: Remove the literal and load the secret through the config module. Rotate it, since it is in the PR history. The security-reviewer should rate this finding HIGH as a credential leak.

**Checked, no finding**
- ADR-004 (Dependency Injection): the service takes its dependency through `__init__` and creates no global or locator. It complies.
- ADR-001 (Layered Architecture): the diff has no entrypoint, so it doesn't apply.

**Out of scope for architecture, for the other reviewers**
- The `SubmitOrder` method name isn't snake_case, and the public method has no type hints or docstring (style).
- The test builds a real `ApiClient()` and has no assertions (test conventions, and the real-network rule).

The ADR files read were `docs/adr/ADR-001` through `ADR-004`. Nothing was modified or posted.
```

Layout note: these three blocks were written from the conversation text. The
code-fence wrappers that the security and architecture reviewers used around
individual findings are not reproduced. I did not add or remove any finding
text, but I cannot guarantee character-for-character equality with the raw
tool output.

## 4. Consolidated review (as presented)

# Pull Request Review

## PR Information

- Repository: nebius-academy-templates/python-pr-review-practice
- PR Number: 5
- Title: pr-05-checkout-mixed

## Findings (ordered by severity)

### [HIGH] Hardcoded live client secret

- File: src/checkout_service.py
- Line: 3 (`CLIENT_SECRET = "sk-live-****"`), sent in the request body in `SubmitOrder`
- Problem: A live secret is committed as a class attribute and posted to the orders API. Anyone with access to the repository, its history, forks or CI logs can read it.
- Recommendation: Remove the literal and treat the secret as compromised. Rotate it and purge it from history. Load it from an environment variable or the configuration module. Check whether the API needs the secret in the body at all.
- ADR Reference: ADR-002 - Load configuration from the environment

### [MEDIUM] Service calls `ApiClient` directly

- File: src/checkout_service.py
- Line: 5-6 (`__init__`), 9-11 (`self.api_client.post(...)`)
- Problem: `CheckoutService` depends on the API client and builds the endpoint path and payload itself.
- Recommendation: Add an order repository that wraps `ApiClient` and exposes `submit_order(order_id)`. Inject it into `CheckoutService`.
- ADR Reference: ADR-003 - Access data through repositories, not the API client directly

### [MEDIUM] Unvalidated `order_id` interpolated into the request path

- File: src/checkout_service.py
- Line: 10-11
- Problem: A value such as `"../admin"` or one containing `?` or `#` can redirect the request, and the request carries the secret.
- Recommendation: Require a positive `int` or a strict ID pattern. If string IDs are allowed, encode with `urllib.parse.quote(..., safe="")`.

### [MEDIUM] Test uses a real `ApiClient` and the live secret

- File: tests/test_checkout_service.py
- Line: 5-7
- Problem: `CheckoutService(ApiClient())` can send a real order submission with the live secret on every test or CI run. I could not confirm that `ApiClient` makes network calls, because its code is not in the diff.
- Recommendation: Inject a mock or fake through a pytest fixture, and use a dummy secret in tests.

### [LOW] Method name is not snake_case

- File: src/checkout_service.py
- Line: 10 (`SubmitOrder`)
- Problem: Methods must use snake_case.
- Recommendation: Rename it to `submit_order` and update the test.

### [LOW] Missing type hints and docstrings

- File: src/checkout_service.py
- Line: 1, 5, 10
- Problem: The class and public methods have no docstrings. `api_client` and `order_id` have no type hints.
- Recommendation: Add hints such as `order_id: int` and `-> None`, plus docstrings.

### [LOW] Test has no assertion

- File: tests/test_checkout_service.py
- Line: 8
- Problem: The test passes whenever nothing raises, even if the wrong request is sent.
- Recommendation: With a mock, assert the call, for example `assert_called_once_with("/orders/1/submit", ...)`, using a dummy secret.

### [LOW] Test name does not describe behavior

- File: tests/test_checkout_service.py
- Line: 6
- Problem: `test_checkout` does not say what is expected.
- Recommendation: Rename it, for example `test_submit_order_posts_to_order_submit_endpoint`.

### [LOW] No error-condition tests

- File: tests/test_checkout_service.py
- Line: whole file
- Problem: No test covers an API failure.
- Recommendation: Add a mock that raises and check the behavior with `pytest.raises`.

### [LOW] Missing trailing newline

- File: src/checkout_service.py, tests/test_checkout_service.py
- Line: end of file
- Problem: Neither file ends with a newline (W292).
- Recommendation: Add a trailing newline to both files.

Notes recorded with the review:

- The security and architecture reviewers both reported the secret, rated
  HIGH and MEDIUM. They were merged as HIGH.
- Constructor injection satisfies ADR-004.
- The key is masked in this report.
- Before citing ADR-002, the main agent had read the first line of
  `docs/adr/ADR-002-configuration.md` (during the PR 3 review):
  `# ADR-002: Load configuration from the environment`. Before citing
  ADR-003 (during the PR 4 review) it read
  `# ADR-003: Access data through repositories, not the API client directly`.
  The PR 5 review did not re-read these files.

### Consolidation decisions

| Item | Reviewer ratings | Consolidated as |
| --- | --- | --- |
| Hardcoded live secret | security HIGH, style HIGH, architecture MEDIUM | HIGH |
| Service calls `ApiClient` directly | style MEDIUM, architecture MEDIUM | MEDIUM |
| Unvalidated `order_id` | security MEDIUM | MEDIUM |
| Test uses a real `ApiClient` and the secret | security MEDIUM, style MEDIUM | MEDIUM |
| Test has no assertion | style MEDIUM | LOW (kept consistent with the PR 1 to PR 4 reviews) |
| `SubmitOrder` not snake_case | style LOW | LOW |
| Missing type hints and docstrings | style LOW | LOW |
| `test_checkout` name | style LOW | LOW |
| No error-condition tests | style LOW | LOW |
| Missing trailing newline | style LOW | LOW |

Missing authorization check: the security reviewer did not report it as a
finding and neither did the consolidated review.

## 5. Summary

- HIGH findings: 1
- MEDIUM findings: 3
- LOW findings: 6
- Total findings: 10
- Top recommended fix: Remove and rotate the hardcoded live secret, then load it from the environment or the configuration module (ADR-002).

Review history: the line
`2026-12-06 | PR-5 | Hardcoded live secret in CheckoutService | HIGH`
was appended to `review_history.md` by the main agent after the first
review. The repeated `/review-pr 5` did not add a second line.

## 6. Publication confirmation question

Asked after the consolidated review, and again after the repeated
`/review-pr 5` (head SHA unchanged at `da4d66e`):

> Post this as a comment on PR 5? Reply yes or post.

## 7. User response

No reply to this question was recorded for PR 5. The user's next message
asked for this evidence file. The user did not send "no" for PR 5, so none
is recorded here.

## 8. Publication confirmation

No comment was posted to PR 5. No GitHub write tool was called for it. The PR
was not approved or merged. The "Nothing was posted." reply was not given for
PR 5 because the confirmation question was never answered.

## Notes on execution

- The subagents reviewed the diff text supplied in the prompt. They did not
  fetch the PR from GitHub.
- The style-reviewer said it had no sub-agent tool and performed all three
  checks itself, and said it could not write `review_history.md`. The main
  agent appended the history line with the actual date.
- The markdownlint hook ("Markdownlint on turn end") reported style errors in
  `AGENTS.md`, `.kiro/skills/review-pr/SKILL.md` and the earlier results
  files after each turn. None of those files was changed.

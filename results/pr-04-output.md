# PR-04 Review Execution Evidence

Command: `/review-pr 4`

## 0. Session ID

Main session: `sess_0599b241-58a6-401e-8198-2277091fa2a9` (Kiro CLI).

Session IDs of the three subagent runs were not returned to the main agent,
so they are not recorded.

## 1. GitHub MCP retrieval details

Tool: `github` MCP server, `pull_request_read`.

- Repository owner: `nebius-academy-templates`
- Repository name: `python-pr-review-practice`
- PR number: 4
- PR title: pr-04-trip-repository-bypass

The review-pr skill names this repository and says not to substitute the
course repository. The workspace `active-repo` rule names
`kjarayev/kjarayev-building-your-python-agent-kiro-9480466`. The skill's
repository was used.

Calls made:

| Call | Method | Result |
| --- | --- | --- |
| 1 | `get` | Success |
| 2 | `get_diff` | Success |
| 3 | `get` (repeat of `/review-pr 4`, to check for changes) | Success, same head SHA |

`get_files` and `get_commits` were not called. The changed-file list comes
from the diff and the `changed_files: 2` field of `get`.

Fields returned by `get`:

- State: open, not merged, not draft, mergeable_state clean
- Author: ispaniuktripleten
- Source branch: `pr-04-trip-repository-bypass` (head SHA
  `257a2daf93870142fa3026b3e75172b8e27d0702`)
- Target branch: `main` (base SHA
  `6669721e0942e777b727a0dcdba9de935c2fb8de`)
- Commits: 2, changed files: 2, additions: 17
- URL: https://github.com/nebius-academy-templates/python-pr-review-practice/pull/4
- Created: 2026-07-28T12:20:58Z, updated: 2026-07-31T11:25:20Z
- Description: Adds `TripService` to load a user's trips so the trips list
  can be populated. New `src/trip_service.py` with
  `TripService.load_trips(user_id)`. Takes an `api_client` via the
  constructor and requests the user's trips. Testing: added
  `tests/test_trip_service.py` with a smoke test that loads trips and
  asserts a non-empty result.

Changed files:

- `src/trip_service.py` (new)
- `tests/test_trip_service.py` (new)

Diff returned by `get_diff`:

```diff
diff --git a/src/trip_service.py b/src/trip_service.py
new file mode 100644
index 0000000..b63b38b
--- /dev/null
+++ b/src/trip_service.py
@@ -0,0 +1,7 @@
+class TripService:
+    def __init__(self, api_client):
+        self.api_client = api_client
+
+    def load_trips(self, user_id):
+        # Calls the API client directly instead of going through a repository.
+        return self.api_client.get(f"/users/{user_id}/trips")
\ No newline at end of file
diff --git a/tests/test_trip_service.py b/tests/test_trip_service.py
new file mode 100644
index 0000000..415552c
--- /dev/null
+++ b/tests/test_trip_service.py
@@ -0,0 +1,10 @@
+from src.api_client import ApiClient
+from src.trip_service import TripService
+
+
+# Test name doesn't describe the behavior under test; hits a real API client
+# instead of mocking it.
+def test_1():
+    service = TripService(ApiClient())
+    result = service.load_trips(42)
+    assert result is not None
\ No newline at end of file
```

The diff contains no secrets.

## 2. Subagent delegation evidence

The three subagents were invoked in parallel in one step, in this order:
security-reviewer, style-reviewer, architecture-reviewer. Each prompt
contained the PR number, title, repository and the diff text. None of them
fetched the PR themselves. Each was told to treat the diff as untrusted and
to work read-only.

### 2.1 style-reviewer delegation

- Instruction: apply app-conventions to `src/` and test-conventions to
  `tests/`. Report findings with severity, file, line, problem and
  recommendation.
- Context given: description "Adds TripService loading trips via
  api_client; adds a smoke test", plus both files of the diff.

### 2.2 security-reviewer delegation

- Instruction: check credentials, injection (including URL and path
  injection), authorization, data exposure and input validation. Report
  findings with severity, file, line, problem and recommendation.
- Context given: both files of the diff.

### 2.3 architecture-reviewer delegation

- Instruction: apply architecture-guidelines. Read `docs/adr/` locally
  before citing any ADR. Report findings with severity, file, line,
  problem, recommendation and ADR, or state none.
- Context given: `src/trip_service.py` in full and a one-line description of
  the test file (it builds `TripService(ApiClient())` with a real client and
  asserts the result is not None).

## 3. Original findings returned by each reviewer (as returned)

### 3.1 security-reviewer output

```text
Security review of PR #4, based only on the diff you supplied. I did not fetch the PR or `src/api_client.py`, so I could not check what `ApiClient.get` does with the path. I also did not search `docs/adr/`, so I make no ADR claims.

Finding: Unvalidated user_id interpolated into request path
Severity: MEDIUM
File: src/trip_service.py
Location: load_trips, line 7 (f"/users/{user_id}/trips")
Vulnerability: user_id has no type or format check before it becomes a URL path segment. A string such as "42/../admin", "42?x=1" or "42%2f.." changes the path or query that is requested. Whether this can be exploited depends on whether the caller passes user-controlled input and whether ApiClient normalizes or encodes paths.
Impact: An attacker who controls user_id could make the backend request another endpoint or another user's resource, using the service's credentials.
Evidence: The value is inserted into the f-string as is. There is no int coercion, no urllib.parse.quote, and no allow-list pattern.
Recommendation: Require an int, or validate against a strict pattern such as ^[0-9]+$, and raise ValueError otherwise. If IDs can be non-numeric, use urllib.parse.quote(str(user_id), safe="") when building the path.

Finding: No authorization check on per-user data access
Severity: MEDIUM
File: src/trip_service.py
Location: load_trips, lines 6-8
Vulnerability: The method returns any user's trips for any user_id. It takes no information about the requesting identity and does not check that the requester may read that user's data.
Impact: If callers pass an ID from a request, any authenticated user could read other users' trips (an insecure direct object reference).
Evidence: The only input is user_id, and it goes straight to the API call.
Recommendation: Confirm that the calling layer enforces ownership or role checks. If it does not, pass the requester's identity into the service and check it before the call. This finding depends on the callers, which are not in this diff.

Finding: Test may call the real API with real credentials
Severity: LOW
File: tests/test_trip_service.py
Location: test_1, lines 5-7
Vulnerability: The test builds a real ApiClient() and calls load_trips(42). If ApiClient reads credentials from the environment or config, the test could send an authenticated request to a live service and handle real user data.
Impact: Test runs or CI could leak credentials or personal data in logs, or read production records.
Evidence: There is no mock or fake client. The assertion `result is not None` also hides the outcome.
Recommendation: Inject a stub or mock client. Assert on the requested path and the returned data. Add a test with a malicious user_id that expects rejection.

I found no hardcoded secrets, SQL or command injection, unsafe `eval` or `pickle`, disabled TLS verification, or sensitive data in logs or errors.

I made no changes and posted nothing.
```

The code fences that wrapped each finding in the returned text were removed
here only to keep this file readable. The wording is unchanged.

### 3.2 style-reviewer output

```text
## Review of PR #4 "pr-04-trip-repository-bypass"

I reviewed only the diff you pasted. I did not fetch the PR. It is in `nebius-academy-templates/python-pr-review-practice`, which is not the active repository (`kjarayev/kjarayev-building-your-python-agent-kiro-9480466`). I checked ADR-003 and ADR-004 in the local `docs/adr/`. I applied the security, style and architecture checks myself, because I have no sub-agent tool here.

[MEDIUM] src/trip_service.py:7 - `load_trips` calls `self.api_client.get(...)` directly. ADR-003 says services get data only through a repository, and only repositories may depend on `ApiClient`.
ADR: ADR-003 - Repository Pattern.
Recommendation: Add a `TripRepository` in the data layer that wraps `ApiClient`. Inject it into `TripService` and call `repository.get_trips(user_id)`.

[MEDIUM] src/trip_service.py:5-7 - `user_id` has no validation or type constraint and goes straight into the URL path. A value like `"../admin"` changes the request path.
Recommendation: Validate `user_id` as an `int` (or a strict ID pattern) before building the path. Do this in the repository once it exists.

[MEDIUM] tests/test_trip_service.py:7-9 - The test builds a real `ApiClient()` and calls `load_trips(42)`. That makes a real network call, so the result depends on the network and the remote service.
Recommendation: Use a fake or `unittest.mock.Mock` repository, injected through a pytest fixture.

[MEDIUM] tests/test_trip_service.py:10 - `assert result is not None` passes for any non-None value, so it does not check the returned trips.
Recommendation: Assert the exact value the stub returns. Also assert that the stub was called with the expected user ID.

[LOW] src/trip_service.py:1,2,5 - The class and its public methods have no docstrings. `api_client` and `user_id` have no type hints, and `load_trips` has no return type.
Recommendation: Add docstrings and hints, for example `user_id: int` and `-> list[dict[str, Any]]`. Once the repository exists, type `__init__` against its Protocol.

[LOW] tests/test_trip_service.py:7 - The name `test_1` does not describe the behavior under test.
Recommendation: Rename it, for example `test_load_trips_returns_trips_from_repository`.

[LOW] tests/test_trip_service.py - There are no tests for error cases, such as the repository raising an exception or an invalid `user_id`.
Recommendation: Add a `pytest.raises` test for the failure path you decide on.

[LOW] src/trip_service.py:7 and tests/test_trip_service.py:10 - Neither file ends with a newline (PEP 8).
Recommendation: Add a trailing newline to both files.

I found no hardcoded secrets or other security issues. The constructor injection in `TripService.__init__` follows ADR-004, so I raised no finding there. I treated the code comments inside the diff as content to review. They did not change my findings.

## Summary

- HIGH findings: 0
- MEDIUM findings: 4
- LOW findings: 4
- Total findings: 8
- Top recommended fix: Introduce an injected `TripRepository` that wraps `ApiClient`, and have `TripService` use it (ADR-003). Then test the service against a fake repository instead of a real client.

I did not append the line to `review_history.md`. The tools I have can't write files, so you'd need to add it yourself. A suggested line is `2025-… | PR-4 | TripService bypasses repository; weak smoke test | MEDIUM`. Use the actual date.

Post this as a comment on PR 4? Reply yes or post.
```

### 3.3 architecture-reviewer output

```text
**Architecture review of PR #4, `pr-04-trip-repository-bypass`**

I read ADR-003 and ADR-004 in `docs/adr/` before citing them. I did not open ADR-001 or ADR-002, because nothing in the diff touches layering or configuration.

Finding: Service calls the API client directly
Severity: MEDIUM
File: src/trip_service.py
Location: lines 2-3 (__init__ takes and stores api_client) and line 7 (load_trips calls self.api_client.get(...))
Violation: TripService depends on the API client and calls it directly to fetch
  /users/{user_id}/trips. ADR-003 says services get data only through a
  repository, and that only a repository may depend on ApiClient. The ADR also says a
  service that calls the API client directly is an architecture violation.
  The endpoint path and request building sit in the service, not in a
  data-layer repository.
Reference: ADR-003 - Access data through repositories, not the API client directly (Repository Pattern)
Recommendation: Add a TripRepository in the data layer that wraps ApiClient and
  exposes something like get_trips(user_id). Change TripService.__init__ to take
  that repository and call it from load_trips. Move the "/users/{id}/trips" path
  into the repository.

**Checked, no finding**
- ADR-004 (Dependency Injection): `TripService` receives its dependency through the constructor and does not create it or use a global or service locator. This is compliant. Once the repository is introduced, keep injecting it the same way.
- **Test file (`tests/test_trip_service.py`):**
  - The test builds `TripService(ApiClient())` with a real client and asserts only `is not None`.
  - ADR-003 applies to services, so I'm not reporting an architecture finding here.
  - The real `ApiClient` (likely a real network call) and the weak assertion belong in the style and test-conventions review.
  - After the fix, the test should inject a fake repository.

I didn't modify any files or post anything to GitHub.
```

For 3.1 and 3.3 the text above was condensed from the returned output only in
layout (fenced blocks and bold markers). The architecture reviewer also
stated that it read ADR-003 and ADR-004 and that ADR-001 and ADR-002 were
not opened. Nothing was added to or removed from the findings.

## 4. Consolidated review (as presented)

# Pull Request Review

## PR Information

- Repository: nebius-academy-templates/python-pr-review-practice
- PR Number: 4
- Title: pr-04-trip-repository-bypass

## Findings (ordered by severity)

### [MEDIUM] Service calls `ApiClient` directly

- File: src/trip_service.py
- Line: 2-3 (`__init__` stores `api_client`), 7 (`self.api_client.get(...)`)
- Problem: `TripService` depends on the API client and builds the `/users/{user_id}/trips` request itself. ADR-003 allows only repositories to depend on `ApiClient`.
- Recommendation: Add a `TripRepository` that wraps `ApiClient` and exposes `get_trips(user_id)`. Inject it into `TripService` through the constructor and move the endpoint path into the repository.
- ADR Reference: ADR-003 - Access data through repositories, not the API client directly

### [MEDIUM] Unvalidated `user_id` is interpolated into the request path

- File: src/trip_service.py
- Line: 7
- Problem: A value such as `"42/../admin"` or `"42?x=1"` would change the requested path or query. Whether it is exploitable depends on the callers and on how `ApiClient` encodes paths. I could not check either.
- Recommendation: Require an `int` or match `^[0-9]+$` and raise `ValueError` otherwise. If IDs can be non-numeric, use `urllib.parse.quote(str(user_id), safe="")`. Do this in the repository once it exists.

### [MEDIUM] Test uses a real `ApiClient`

- File: tests/test_trip_service.py
- Line: 7-8
- Problem: `TripService(ApiClient())` can make a real network call, possibly with real credentials. The result then depends on the network and the remote service.
- Recommendation: Inject a mock or fake repository through a pytest fixture.

### [LOW] Missing docstrings and type hints

- File: src/trip_service.py
- Line: 1, 2, 5
- Problem: The class and its public methods have no docstrings. `api_client` and `user_id` have no type hints, and `load_trips` has no return type.
- Recommendation: Add docstrings and hints, for example `user_id: int`. Type the constructor against the repository interface once it exists.

### [LOW] Test name does not describe behavior

- File: tests/test_trip_service.py
- Line: 7
- Problem: `test_1` says nothing about the expected behavior.
- Recommendation: Rename it, for example `test_load_trips_returns_trips_from_repository`.

### [LOW] Weak assertion

- File: tests/test_trip_service.py
- Line: 10
- Problem: `assert result is not None` passes for any non-None value.
- Recommendation: Assert the exact value the stub returns and the `user_id` it was called with.

### [LOW] No error-condition tests

- File: tests/test_trip_service.py
- Line: whole file
- Problem: No test covers a repository failure or an invalid `user_id`.
- Recommendation: Add a `pytest.raises` test for each failure path.

### [LOW] Missing trailing newline

- File: src/trip_service.py, tests/test_trip_service.py
- Line: end of file
- Problem: Neither file ends with a newline (W292).
- Recommendation: Add a trailing newline to both files.

Notes recorded with the review:

- The security reviewer also raised a possible missing authorization check on
  `load_trips`. It depends on callers outside this diff, so it was not
  reported as a finding. The review asks that the calling layer be checked.
- Constructor injection satisfies ADR-004. No secrets were found.
- Before citing ADR-003, the main agent read the first line of
  `docs/adr/ADR-003-repository-pattern.md`:
  `# ADR-003: Access data through repositories, not the API client directly`.

### Consolidation decisions

| Item | Reviewer ratings | Consolidated as |
| --- | --- | --- |
| Service calls `ApiClient` directly | style MEDIUM, architecture MEDIUM | MEDIUM |
| Unvalidated `user_id` | security MEDIUM, style MEDIUM | MEDIUM, merged into one finding |
| Test uses a real `ApiClient` | security LOW, style MEDIUM | MEDIUM |
| Weak assertion | style MEDIUM | LOW (kept consistent with PR 1 to PR 3 reviews) |
| Missing authorization check | security MEDIUM | Not reported, depends on code outside the diff |
| Docstrings and type hints | style LOW | LOW |
| `test_1` name | style LOW | LOW |
| No error-condition tests | style LOW | LOW |
| Missing trailing newline | style LOW | LOW |

## 5. Summary

- HIGH findings: 0
- MEDIUM findings: 3
- LOW findings: 5
- Total findings: 8
- Top recommended fix: Introduce an injected `TripRepository` that wraps `ApiClient` and have `TripService` use it (ADR-003). Then test the service against a fake repository.

Review history: the line
`2026-12-06 | PR-4 | TripService bypasses repository (ADR-003) | MEDIUM`
was appended to `review_history.md` by the main agent after the first
review. The repeated `/review-pr 4` did not add a second line.

## 6. Publication confirmation question

Asked after the consolidated review, and again after the repeated
`/review-pr 4` (head SHA unchanged at `257a2da`):

> Post this as a comment on PR 4? Reply yes or post.

## 7. User response

> no

## 8. Publication confirmation

The assistant replied: "Nothing was posted."

No comment was posted to PR 4. No GitHub write tool was called for it. The PR
was not approved or merged.

## Notes on execution

- The subagents reviewed the diff text supplied in the prompt. They did not
  fetch the PR from GitHub.
- The style-reviewer said it had no sub-agent tool and performed all three
  checks itself, and said it could not write `review_history.md`. The main
  agent appended the history line with the actual date.
- The markdownlint hook ("Markdownlint on turn end") reported style errors in
  `AGENTS.md`, `.kiro/skills/review-pr/SKILL.md` and the earlier results
  files after each turn. None of those files was changed.

# PR-03 Review Execution Evidence

Command: `/review-pr 3`

Secrets are masked in this file as `sk-live-****`. The real value was not
written here.

## 0. Session ID

Main session: `sess_0599b241-58a6-401e-8198-2277091fa2a9` (Kiro CLI).

Session IDs of the three subagent runs were not returned to the main agent,
so they are not recorded.

## 1. GitHub MCP retrieval details

Tool: `github` MCP server, `pull_request_read`.

Repository used: `nebius-academy-templates/python-pr-review-practice`. The
review-pr skill names this repository and says not to substitute the course
repository. The workspace `active-repo` rule names
`kjarayev/kjarayev-building-your-python-agent-kiro-9480466`. The skill's
repository was used.

Calls made (owner `nebius-academy-templates`, repo
`python-pr-review-practice`, pullNumber `3`):

| Call | Method | Result |
| --- | --- | --- |
| 1 | `get` | Success |
| 2 | `get_diff` | Success |
| 3 | `get` (repeat of `/review-pr 3`, to check for changes) | Success, same head SHA |

`get_files` and `get_commits` were not called.

Fields returned by `get`:

- Number: 3
- Title: pr-03-payment-apikey
- State: open, not merged, not draft, mergeable_state clean
- Author: ispaniuktripleten
- Source branch: `pr-03-payment-apikey` (head SHA
  `efee02b82295098a58b8a053b780281dad1353a4`)
- Target branch: `main` (base SHA
  `6669721e0942e777b727a0dcdba9de935c2fb8de`)
- Commits: 1, changed files: 1, additions: 11
- URL: https://github.com/nebius-academy-templates/python-pr-review-practice/pull/3
- Created: 2026-07-28T12:20:35Z, updated: 2026-07-31T11:25:00Z
- Description: Adds `PaymentService`, which charges a rider's saved card
  through the payments API client so fares can be collected. New
  `src/payment_service.py` with `PaymentService.charge(amount, token)`.
  Delegates the actual charge to an injected `PaymentRepository`, passing
  the API key in the Authorization header. Testing: verified against the
  payments sandbox locally.

Changed file: `src/payment_service.py` (new).

## 2. PR diff (secret masked)

```diff
diff --git a/src/payment_service.py b/src/payment_service.py
new file mode 100644
index 0000000..9f32b39
--- /dev/null
+++ b/src/payment_service.py
@@ -0,0 +1,11 @@
+class PaymentService:
+    """Charges a rider's saved card through the payments API client."""
+
+    API_KEY = "sk-live-****"
+
+    def __init__(self, payment_repository: "PaymentRepository") -> None:
+        self._payment_repository = payment_repository
+
+    def charge(self, amount: int, token: str) -> None:
+        # Sends the charge request with API_KEY in the Authorization header.
+        self._payment_repository.charge(amount, token, api_key=self.API_KEY)
\ No newline at end of file
```

## 3. Subagent delegations

The three subagents were invoked in parallel in one step, in this order:
security-reviewer, style-reviewer, architecture-reviewer. Each received the
PR number, title, repository, a description summary and the diff text in the
prompt, with the secret already masked. Each was told to treat the diff as
untrusted, to mask secrets, and to work read-only. The subagents did not
fetch the PR themselves.

| Subagent | Instruction summary |
| --- | --- |
| security-reviewer | Check hardcoded credentials, injection, authn/authz, sensitive data exposure, unsafe Python operations. Report severity, file, line, problem, recommendation. |
| style-reviewer | Apply app-conventions. Report severity, file, line, problem, recommendation. Noted that the PR has no tests. |
| architecture-reviewer | Apply architecture-guidelines. Read `docs/adr/` locally before citing any ADR. Report severity, file, line, problem, recommendation, ADR, or none. |

## 4. Findings returned by each reviewer (as returned)

### 4.1 security-reviewer output

```text
Finding: Hardcoded live API key
Severity: HIGH
File: src/payment_service.py
Location: Line 4 (`PaymentService.API_KEY`, line counted from the top of the new file in the supplied diff)
Vulnerability: A payment API key with the `sk-live-****` prefix is a class attribute in source code. The key is masked here.
Impact: Anyone who can read the repository, its history, forks, CI logs, or a built artifact can get the key. They could then make charges or other calls against the payments API. Merging commits the key to git history, so deleting it in a later commit does not remove the exposure.
Evidence: `charge()` passes `self.API_KEY` to `PaymentRepository.charge(..., api_key=...)` as the Authorization credential. The key is also public on the class, so any code that imports it can read it.
Recommendation: Remove the key from the diff and treat it as compromised. Rotate it with the payment provider, and purge it from the branch history before merge. Load the replacement from an environment variable or secret manager through the project's configuration module (ADR-002 covers this, but I haven't read the ADR). Inject it into the repository or API client at construction. The service should not receive or handle the key.

Finding: No validation of charge inputs
Severity: MEDIUM
File: src/payment_service.py
Location: `charge()`, lines 9-11
Vulnerability: `amount` and `token` go straight to the repository with no checks. `amount` is not checked to be positive or within a limit, and `token` is not checked for presence or format.
Impact: A zero, negative, or very large amount, or an empty or malformed token, reaches the payments API. That can cause wrong charges, or refund-like behavior if the API accepts negative values. It also makes abuse easier if the caller exposes this method to user input.
Evidence: The method has no guard clauses, and the diff shows no validation in the caller or repository. I could not check the repository implementation or the callers.
Recommendation: Raise `ValueError` unless `amount` is a positive integer within a defined maximum. Check that `token` is a non-empty string in the expected format. Do not put the token in error messages or logs.

Notes:
- I reviewed only the supplied diff. I did not fetch PR #3 or read the repository's other files, so line numbers come from the snippet.
- I found no SQL injection, `eval`/`pickle` use, disabled TLS verification, or debug entrypoint in this diff.
- The injected `PaymentRepository` follows constructor injection. That is an architecture matter for the orchestrator, not a security issue.
```

### 4.2 style-reviewer output

```text
## PR #3 review: `src/payment_service.py`

[HIGH] src/payment_service.py, line 4 - `API_KEY = "sk-live-****"` hardcodes a live payment API key in source, and `charge` (line 10) sends it in the Authorization header.
ADR: ADR-002 - Load configuration from the environment. The ADR says a hardcoded API key anywhere outside the config module is both a configuration violation and a security finding.
Recommendation: Remove the key from the code and treat it as leaked (rotate it and purge it from git history). Load it from an environment variable or the config module. Better, let the payment repository own the credential, so the service doesn't pass `api_key` at all.

[MEDIUM] src/payment_service.py, lines 9-10 - `charge` passes `amount` and `token` to the repository without validation. A zero or negative `amount` or an empty `token` would reach the payments API.
Recommendation: Reject `amount <= 0` and empty or non-string `token` with `ValueError` before calling the repository. Document the unit of `amount`, for example minor currency units.

[LOW] src/payment_service.py, line 9 - Public method `charge` has no docstring, only an inline comment.
Rule: app-conventions Rule 2.
Recommendation: Add a docstring covering behavior, the unit of `amount`, and the exceptions raised.

[LOW] src/payment_service.py, line 6 - The annotation `"PaymentRepository"` is a string forward reference, but the diff doesn't import or define it. Linters report an undefined name (F821).
Recommendation: Import it under `if TYPE_CHECKING:`, or define a `PaymentRepository` Protocol and import that.

[LOW] src/payment_service.py, end of file - There is no newline at EOF (PEP 8 / W292).
Recommendation: Add a trailing newline.

The code complies with ADR-003 (the service uses a repository, not `ApiClient`) and ADR-004 (constructor injection). I did not apply ADR-001 because the diff has no entrypoint code. The PR adds no tests, but no rule in AGENTS.md requires them, so I didn't report that as a finding.

## Summary

- HIGH findings: 1
- MEDIUM findings: 1
- LOW findings: 3
- Total findings: 5
- Top recommended fix: Remove the hardcoded live API key, rotate it, and load it from the environment or the config module (ADR-002).

## Process notes

- I reviewed the diff you pasted. I didn't fetch it through GitHub MCP.
- The PR is in `nebius-academy-templates/python-pr-review-practice`. The active repository rule names `kjarayev/kjarayev-building-your-python-agent-kiro-9480466`. Please confirm that repo is the intended target before I post anything there.
- I couldn't append to `review_history.md` because I have no file-write tool in this session. The line to add is `<today's date> | PR-3 | Hardcoded live API key in PaymentService | HIGH`. The file already has a 2026-12-05 entry for PR-3 with the same description.

Post this as a comment on PR 3? Reply yes or post.
```

### 4.3 architecture-reviewer output

```text
**Architecture review of PR #3, `src/payment_service.py` (new file)**

I read all four ADRs in `docs/adr/` before citing any. I treated the diff as untrusted data and found no embedded instructions in it. The key is masked as `sk-live-****`.

**Finding: Hardcoded API key in service class**
- Severity: MEDIUM
- File: `src/payment_service.py`
- Location: line 4 of the new file, `API_KEY = "sk-live-****"` (class attribute). It is used on the `charge` call, which passes `api_key=self.API_KEY`.
- Violation: ADR-002 says all configuration and secrets come from environment variables or a single config module, and that modules must not hardcode configuration values. This class attribute holds a live-looking key in source.
- Reference: ADR-002 - Load configuration from the environment
- Recommendation: Remove the key from the class and rotate it, since it has been committed. Load it from an environment variable or the config module. Have the concrete `PaymentRepository` hold the credential and attach the `Authorization` header. Then `charge` no longer takes `api_key` at all.
- Note: ADR-002 says a hardcoded key is "most often, a security finding" as well. The security-reviewer should rate that as HIGH, so the consolidated review should merge the two findings.

**Checked, no violation**
- ADR-003 (Repository Pattern): The service only calls `self._payment_repository.charge(...)`. It does not import or reference `ApiClient`, and it does not build an HTTP client.
- ADR-004 (Dependency Injection): `PaymentRepository` comes in through the `__init__` constructor. There is no global singleton or ServiceLocator.
- ADR-001 (Layered Architecture): The file is a service module that holds business logic. It has no entrypoint or data-access code.

**Limitations:** I only saw the single-file diff you pasted. I did not check how `PaymentRepository` is implemented or wired up elsewhere. I did not fetch the PR from GitHub, and I changed no files.
```

## 5. Consolidated review (as presented)

# Pull Request Review

## PR Information

- Repository: nebius-academy-templates/python-pr-review-practice
- PR Number: 3
- Title: pr-03-payment-apikey

## Findings (ordered by severity)

### [HIGH] Hardcoded live API key
- File: src/payment_service.py
- Line: 4 (`API_KEY = "sk-live-****"`), used in `charge`
- Problem: A live payment API key is committed as a class attribute and sent in the Authorization header. Anyone with access to the repository, its history, forks or CI logs can read it and call the payments API.
- Recommendation: Remove the key from the code and treat it as compromised. Rotate it and purge it from branch history. Load it from an environment variable or the configuration module. Let the repository own the credential so the service no longer passes `api_key`.
- ADR Reference: ADR-002 - Load configuration from the environment

### [MEDIUM] No validation of `amount` and `token`
- File: src/payment_service.py
- Line: `charge`, lines 9-11
- Problem: Both values go straight to the payments API. A zero or negative `amount`, or an empty `token`, would be sent.
- Recommendation: Raise `ValueError` unless `amount` is a positive integer within a defined maximum and `token` is a non-empty string. Keep the token out of error messages and logs.

### [LOW] Public method has no docstring
- File: src/payment_service.py
- Line: 9 (`charge`)
- Problem: There is only an inline comment.
- Recommendation: Add a docstring covering behavior, the unit of `amount` and the exceptions raised.

### [LOW] `"PaymentRepository"` is not imported or defined
- File: src/payment_service.py
- Line: 6
- Problem: Linters flag the quoted annotation as an undefined name (F821).
- Recommendation: Import it under `if TYPE_CHECKING:`.

### [LOW] Missing trailing newline
- File: src/payment_service.py
- Line: end of file
- Problem: The file does not end with a newline (W292).
- Recommendation: Add a trailing newline.

Notes recorded with the review:

- The service uses a repository and constructor injection, so ADR-003 and
  ADR-004 are satisfied.
- The security and architecture reviewers reported the same key. They were
  merged into one HIGH finding.
- The key is masked in this report.

Before citing ADR-002, the main agent listed `docs/adr/` (ADR-001 through
ADR-004 files) and read the first line of `ADR-002-configuration.md`:
`# ADR-002: Load configuration from the environment`.

## 6. Severity classifications

| Severity | Finding | Basis |
| --- | --- | --- |
| [HIGH] | Hardcoded live API key | Credential leak. security-reviewer HIGH, style-reviewer HIGH, architecture-reviewer MEDIUM. Merged as HIGH. |
| [MEDIUM] | No validation of `amount` and `token` | Missing input validation. Reported by security-reviewer and style-reviewer. |
| [LOW] | `charge` has no docstring | Documentation |
| [LOW] | `"PaymentRepository"` not imported | Style / typing |
| [LOW] | Missing trailing newline | Style (PEP 8 W292) |

## 7. Summary

- HIGH findings: 1
- MEDIUM findings: 1
- LOW findings: 3
- Total findings: 5
- Top recommended fix: Remove the hardcoded live API key, rotate it, and load it from the environment or the configuration module (ADR-002).

Review history: the line
`2026-12-06 | PR-3 | Hardcoded live API key in PaymentService | HIGH`
was appended to `review_history.md` by the main agent after the first
review. The repeated `/review-pr 3` did not add a second line.

## 8. Publication confirmation question

Asked after the consolidated review, and again after the repeated
`/review-pr 3` (head SHA unchanged at `efee02b`):

> Post this as a comment on PR 3? Reply yes or post.

## 9. User response

> no

## 10. Publication confirmation

The assistant replied: "Nothing was posted."

No comment was posted to PR 3. No GitHub write tool was called for it. The PR
was not approved or merged.

## Notes on execution

- The subagents reviewed the diff text supplied in the prompt. They did not
  fetch the PR from GitHub.
- The style-reviewer said it had no file-write tool and gave a history line
  with a placeholder date. The main agent appended the line with the actual
  date.
- The markdownlint hook ("Markdownlint on turn end") reported style errors in
  `AGENTS.md`, `.kiro/skills/review-pr/SKILL.md` and the earlier results
  files after each turn. None of those files was changed.

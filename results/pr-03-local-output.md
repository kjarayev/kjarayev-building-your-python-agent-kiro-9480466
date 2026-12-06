# PR-03 Local Sample Review

Input: local file `samples/pr-03-security.diff`. No GitHub PR was retrieved
and nothing was posted to GitHub.

All credentials are masked in this file. The real values were not written
here. Masking used: API key `sk-prod-****`, passwords `****`, usernames and
emails shortened to `dep****`, `qa****@example.com` and `adm****@example.com`.

The diff changes two files: `src/api_client.py` and `src/login_service.py`.

Numbering note: the diff's hunk headers (`-1,8 +1,26` and `-8,7 +8,13`) do
not match its content. Line numbers below count the new-file lines in
content order: 28 lines for `src/api_client.py`, and lines 8 to 22 for
`src/login_service.py`. The same numbered listing was given to all three
reviewers.

## Code reviewed (masked)

Legend: `+` is an added line and a space is an unchanged context line.

```text
src/api_client.py
  1 + import requests
  2 +
  3 +
  4   class ApiClient:
  5 +     BASE_URL = "https://api.example.com/v2"
  6 +     API_KEY = "sk-prod-****"
  7 +
  8 +     # admin credentials for the internal dashboard endpoint
  9 +     ADMIN_USER = "dep****"
 10 +     ADMIN_PASS = "****"
 11
 12 +     def get(self, path: str, user_id: str | None = None) -> dict:
 13 +         headers = {"Authorization": f"Bearer {self.API_KEY}"}
 14 +         params = {}
 15 +         if user_id is not None:
 16 +             # pass user id directly in the query so the server can look them up
 17 +             params["user_id"] = user_id
 18 +         return requests.get(f"{self.BASE_URL}{path}", headers=headers, params=params).json()
 19
 20 +     def post(self, path: str, payload: dict) -> dict:
 21 +         headers = {"Authorization": f"Bearer {self.API_KEY}"}
 22 +         return requests.post(f"{self.BASE_URL}{path}", json=payload, headers=headers).json()
 23 +
 24 +     def fetch_admin_stats(self) -> dict:
 25 +         return requests.get(
 26 +             "https://internal.example.com/admin/stats",
 27 +             auth=(self.ADMIN_USER, self.ADMIN_PASS),
 28 +         ).json()

src/login_service.py
  8
  9       def log_in(self, email: str, password: str) -> None:
 10           self.is_loading = True
 11 +         # pre-fill for QA convenience — remove before release
 12 +         email = email or "qa****@example.com"
 13 +         password = password or "****"
 14           try:
 15               self._auth_repository.sign_in(email, password)
 16           except Exception as exc:
 17               self.error_message = str(exc)
 18           finally:
 19               self.is_loading = False
 20 +
 21 +     def debug_log_in(self) -> None:
 22 +         self._auth_repository.sign_in("adm****@example.com", "****")
```

The diff also removes the class docstring
`"""Thin wrapper around the team's shared HTTP client."""` and the stub
bodies (`...`) of `get` and `post`.

## Evidence that all three reviewers were invoked

The three reviewers were invoked in parallel in one step and each returned
output. The prompts contained the masked, numbered listing above. They did
not read the file themselves.

| Reviewer | Invoked | Returned output | Instruction summary |
| --- | --- | --- | --- |
| style-reviewer | Yes | Yes (10 findings) | Apply app-conventions and the AGENTS.md Application Code rules to the added lines. Do not claim to have delegated. |
| security-reviewer | Yes | Yes (6 findings) | Check hardcoded API and admin credentials, QA fallbacks, debug or backdoor authentication, missing input validation, injection, TLS, unsafe operations. |
| architecture-reviewer | Yes | Yes (6 findings) | Apply architecture-guidelines. Read `docs/adr/` and verify each ADR before citing it. |

Knowledge skills: app-conventions was applied through the style-reviewer
prompt and architecture-guidelines through the architecture-reviewer prompt.
The architecture-reviewer reported reading `docs/adr/` ADR-001 to ADR-004.
The style-reviewer reported it did not check `docs/adr/` and cited no ADR.

## Original reviewer findings

### style-reviewer output

```text
Local review of `samples/pr-03-security.diff`. The sample has no PR, so nothing is posted. I applied the app-conventions skill and the AGENTS.md Application Code rules to the "+" lines, using your line numbering. Credentials stay masked.

[HIGH] src/api_client.py:6 - Production API key is hardcoded in `API_KEY` (`sk-prod-****`) and sent as a Bearer token on lines 13 and 21. Recommendation: Remove it from source and rotate it. Load it from an environment variable or the project's configuration module.

[HIGH] src/api_client.py:8-10, 27 - Administrator credentials are hardcoded in `ADMIN_USER` (`dep****`) and `ADMIN_PASS` (`****`). `fetch_admin_stats` uses them for basic auth. Recommendation: Remove and rotate them. Supply admin access through a secret store or environment configuration.

[HIGH] src/login_service.py:11-13 - `log_in` falls back to QA credentials (`qa****@example.com` / `****`) when the inputs are empty. This allows authentication with embedded credentials and hides missing-input errors. The "remove before release" comment is not a control. Recommendation: Delete the fallback. Validate that email and password are non-empty and raise `ValueError` if they aren't. Put QA defaults in test fixtures.

[HIGH] src/login_service.py:21-22 - `debug_log_in` is a debug backdoor. It signs in as an admin (`adm****@example.com` / `****`) with no arguments and no guard. Recommendation: Remove the method and rotate that account's password. Use test fixtures for debug access.

[MEDIUM] src/api_client.py:18, 22, 25-28 - The `requests.get` and `requests.post` calls have no `timeout`, no `raise_for_status()` and no handling of `requests.RequestException`. A hung server blocks the caller indefinitely. `.json()` runs on error or non-JSON responses, so it raises an unrelated `JSONDecodeError` or returns an error body as if it were data. Recommendation: Pass an explicit timeout (a named constant). Call `response.raise_for_status()`. Catch `requests.RequestException` and re-raise a meaningful error with `from exc`.

[LOW] src/api_client.py:4, 12, 20, 24 and src/login_service.py:21 - The public class `ApiClient` and the public methods `get`, `post`, `fetch_admin_stats` and `debug_log_in` have no docstrings. The PR also removed the existing class docstring. Recommendation: Restore the class docstring and add short docstrings describing each method's behavior, parameters and raised errors. (`debug_log_in` should be removed anyway.)

[LOW] src/api_client.py:12, 20, 24 - The return types are a bare `dict`, and `payload: dict` is untyped in its contents. Recommendation: Use `dict[str, Any]` (or a TypedDict or model if the response shape is known).

[LOW] src/api_client.py:13, 21 - The Authorization header dict is built identically in two methods. Recommendation: Extract a private `_auth_headers()` helper, or set the headers once on a `requests.Session`.

[LOW] src/api_client.py:18 - The line is about 90 characters, which is over the PEP 8 79-column limit and the common 88-column limit. Recommendation: Assign the response to a variable and wrap the call arguments.

[LOW] src/api_client.py:26 - The internal admin URL `https://internal.example.com/admin/stats` is a hardcoded literal, separate from `BASE_URL`. Recommendation: Move it to a named constant sourced from configuration.

## Summary

- HIGH findings: 4
- MEDIUM findings: 1
- LOW findings: 5
- Total findings: 10
- Top recommended fix: Remove all hardcoded credentials (API key, admin login, QA fallback, `debug_log_in` backdoor), rotate every exposed secret, and load secrets from environment or approved secret management.

Notes:
- I did not append to `review_history.md`, because you asked for a read-only review. I did not cite ADRs, because I didn't check `docs/adr/`.
- Naming follows the conventions: `ApiClient` is PascalCase, and the methods and constants are snake_case and UPPER_CASE.
- I didn't flag `params["user_id"] = user_id`. It is URL-encoded by `requests`, and nothing shows a violation.
```

### security-reviewer output

```text
Review of `samples/pr-03-security.diff` (local file, no GitHub PR). Credentials stay masked.

[HIGH] src/api_client.py, line 6: `API_KEY` holds a hardcoded production API key (`sk-prod-****`). It is sent as a Bearer token on lines 13 and 21.
Recommendation: Remove it from source and rotate it, because it is now in the diff and git history. Load the key from an environment variable or the configuration module (ADR-002).

[HIGH] src/api_client.py, lines 9-10: `ADMIN_USER` (`dep****`) and `ADMIN_PASS` are hardcoded administrator credentials. Line 27 uses them for basic auth against `https://internal.example.com/admin/stats`.
Recommendation: Remove and rotate them. Use a secret store or environment variables, and give the dashboard a scoped service credential instead of a shared admin login.

[HIGH] src/login_service.py, lines 11-13: `log_in` replaces empty input with QA fallback credentials (`qa****@example.com` and `****`). An empty email or password therefore signs in as the QA account, which is an authentication bypass. The "remove before release" comment is not enforced.
Recommendation: Delete the fallback. Reject empty email or password before calling `sign_in`. Keep QA test accounts in test fixtures or environment configuration.

[HIGH] src/login_service.py, lines 21-22: `debug_log_in` is a public method that signs in as an admin (`adm****@example.com`) with a hardcoded password and takes no arguments. Anyone who can call it gets admin access.
Recommendation: Remove the method. If a debug login is needed, gate it behind a non-production build flag and read the credentials from the environment.

[MEDIUM] src/api_client.py, lines 12-22: `path` and `user_id` are not validated. `path` is concatenated into the URL on lines 18 and 22, so values like `../` or `?x=` can alter the target endpoint on the fixed host. `user_id` is passed through `params`, which `requests` URL-encodes, so it is not an injection risk. It is still unconstrained.
Recommendation: Allowlist or validate `path` (a leading `/`, no `..`, no `?` or `#`). Validate the format of `user_id`.

[LOW] src/api_client.py, lines 18, 22, 25-28: The requests set no `timeout`, and `.json()` is called without `raise_for_status()`. A hung upstream can block the caller, and error responses are returned as if they were data.
Recommendation: Add an explicit timeout and call `raise_for_status()` before parsing.

Checked and not issues:
- TLS verification is not disabled. Both URLs use HTTPS and `verify=False` is never set.
- There is no `eval`, `exec`, `pickle`, YAML loading, subprocess use or SQL in the added lines.
- `str(exc)` stored in `error_message` (login_service.py, line 17) is an unchanged context line, so this PR did not introduce it.
- The admin request on line 27 uses HTTPS, so the problem there is the credential source only.

## Summary

- HIGH findings: 4
- MEDIUM findings: 1
- LOW findings: 1
- Total findings: 6
- Top recommended fix: Remove all hardcoded and fallback credentials and the `debug_log_in` backdoor. Rotate the API key and admin credentials, and load secrets from the environment or a secret store.

I did not append to `review_history.md`, because you asked for a read-only review. No GitHub PR exists for this diff, so there is nothing to post. Tell me if you want the history line added.
```

### architecture-reviewer output

```text
Architecture review of `samples/pr-03-security.diff`: 6 findings (4 HIGH, 2 MEDIUM), all under ADR-002. I read all four ADRs in `docs/adr/` and checked the added lines against each. Credentials are masked.

## Findings

**Finding: Hardcoded production API key**
Severity: HIGH
File: src/api_client.py
Location: line 6 (`API_KEY = "sk-prod-****"`)
Violation: ADR-002 says secrets are loaded from environment variables or the single config module, and that modules do not hardcode configuration values. A production key is a class attribute here.
Reference: ADR-002 - Load configuration from the environment
Recommendation: Remove the key from source and rotate it, since it is now in the diff. Read it through the config module or an environment variable. Fail at startup if it is missing.

**Finding: Hardcoded admin credentials**
Severity: HIGH
File: src/api_client.py
Location: lines 8-10 (`ADMIN_USER = "dep****"`, `ADMIN_PASS = "****"`)
Violation: Admin username and password are hardcoded in the shared client. ADR-002 says the same hardcoding rule applies to passwords.
Reference: ADR-002 - Load configuration from the environment
Recommendation: Remove and rotate the credentials. Load them from the config module or a secret store.

**Finding: Hardcoded QA fallback credentials**
Severity: HIGH
File: src/login_service.py
Location: lines 11-13 (`email or "qa****@example.com"`, `password or "****"`)
Violation: Credentials are embedded in business logic as defaults. Empty input silently signs in as the QA account instead of failing. ADR-002 requires secrets to come from environment variables or the config module.
Reference: ADR-002 - Load configuration from the environment
Recommendation: Remove the fallbacks. Reject empty input. If QA needs defaults, supply them through the config module in QA environments only.

**Finding: Hardcoded admin credentials in `debug_log_in`**
Severity: HIGH
File: src/login_service.py
Location: line 22 (`sign_in("adm****@example.com", "****")`)
Violation: An admin email and password are hardcoded in a service method. The same literal credentials also appear in `api_client.py`.
Reference: ADR-002 - Load configuration from the environment
Recommendation: Remove the method and rotate the credential. Any legitimate debug sign-in must take its credentials from configuration.

**Finding: Hardcoded API base URL**
Severity: MEDIUM
File: src/api_client.py
Location: line 5 (`BASE_URL = "https://api.example.com/v2"`)
Violation: An environment-specific endpoint is fixed in code, so it cannot differ between environments. ADR-002 says modules do not hardcode configuration values.
Reference: ADR-002 - Load configuration from the environment
Recommendation: Read the base URL from the config module or an environment variable.

**Finding: Hardcoded internal admin endpoint**
Severity: MEDIUM
File: src/api_client.py
Location: line 26 (`"https://internal.example.com/admin/stats"`)
Violation: A second environment-specific URL is hardcoded, and it bypasses `BASE_URL`.
Reference: ADR-002 - Load configuration from the environment
Recommendation: Move the host to configuration. Apply the same URL handling as the other endpoints.

## ADRs with no violation

- **ADR-001 Layered Architecture:** No violation. The changed code is a client wrapper and a service, not an entrypoint. No request parsing or output formatting was added to a layer where it doesn't belong.
- **ADR-003 Repository Pattern:** No violation. `LoginService` still uses `self._auth_repository` and never references `ApiClient`. `ApiClient` is the layer repositories are meant to wrap, so the new `requests` calls inside it are allowed.
- **ADR-004 Dependency Injection:** No violation in the added lines. The new code adds no module-level singleton and no service-locator lookup. `debug_log_in` uses the same `_auth_repository` as `log_in`. I couldn't see `LoginService.__init__`, so I haven't checked how that repository is injected.

## Not reported

Neither of these maps to an ADR, and both belong with the security reviewer:
- Line 17 of `api_client.py` passes `user_id` straight into the query.
- The `requests` calls on lines 18, 22 and 25-28 of `api_client.py` have no timeout and no status check.

I did not write to `review_history.md` or post anything, because this was a local, read-only review.
```

Layout note: these three outputs are reproduced from the conversation text
as returned. The credentials in them were already masked, because the
reviewers only received masked input.

## Consolidated review

# Local Sample Review

## Sample Information

- Source: `samples/pr-03-security.diff` (local file, no GitHub PR)
- Files reviewed: `src/api_client.py`, `src/login_service.py`

## Findings

### [HIGH] Hardcoded production API key

- File: src/api_client.py
- Line: 6 (`API_KEY = "sk-prod-****"`), used on lines 13 and 21
- Problem: A production API key is committed as a class attribute and sent as a Bearer token on every request. Anyone with access to the repository, its history or CI logs can read it.
- Recommendation: Remove the key and treat it as compromised. Rotate it and load the replacement from an environment variable or the configuration module. Fail at startup if it is missing.
- ADR Reference: ADR-002 - Load configuration from the environment

### [HIGH] Hardcoded administrator credentials

- File: src/api_client.py
- Line: 9-10 (`ADMIN_USER`, `ADMIN_PASS`), used on line 27
- Problem: An admin username and password are hardcoded and used for basic auth against the internal admin endpoint.
- Recommendation: Remove and rotate them. Load them from a secret store or the configuration module, and prefer a scoped service credential over a shared admin login.
- ADR Reference: ADR-002 - Load configuration from the environment

### [HIGH] QA fallback credentials in `log_in`

- File: src/login_service.py
- Line: 11-13
- Problem: An empty email or password is replaced with QA credentials (`qa****@example.com` and `****`). Empty input therefore signs in as the QA account, which bypasses authentication. The "remove before release" comment is not a control.
- Recommendation: Delete the fallback and reject empty email or password with `ValueError` before calling `sign_in`. Keep QA accounts in test fixtures or QA-only configuration.
- ADR Reference: ADR-002 - Load configuration from the environment

### [HIGH] Debug backdoor login `debug_log_in`

- File: src/login_service.py
- Line: 21-22
- Problem: A public method signs in as an admin (`adm****@example.com`) with a hardcoded password, takes no arguments and has no guard. Anyone who can call it gets admin access.
- Recommendation: Remove the method and rotate the account's password. If a debug login is needed, gate it behind a non-production flag and read the credentials from the environment.
- ADR Reference: ADR-002 - Load configuration from the environment

### [MEDIUM] Hardcoded base URL and internal admin URL

- File: src/api_client.py
- Line: 5 (`BASE_URL`), 26 (internal admin URL)
- Problem: Two environment-specific URLs are fixed in code, and the admin URL bypasses `BASE_URL`.
- Recommendation: Read both from the configuration module or environment variables.
- ADR Reference: ADR-002 - Load configuration from the environment

### [MEDIUM] `path` and `user_id` are not validated

- File: src/api_client.py
- Line: 12-22
- Problem: `path` is concatenated into the URL on lines 18 and 22, so values such as `../` or `?x=` can change the target endpoint on the fixed host. `user_id` goes through `params`, which `requests` URL-encodes, so it is not an injection risk, but it is unconstrained.
- Recommendation: Validate `path` (leading `/`, no `..`, no `?` or `#`) and constrain the format of `user_id`.

### [MEDIUM] No timeout, status check or error handling on HTTP calls

- File: src/api_client.py
- Line: 18, 22, 25-28
- Problem: The `requests` calls have no `timeout` and no `raise_for_status()`, and `RequestException` is not handled. A hung server blocks the caller, and `.json()` runs on error or non-JSON responses, so an error body is returned as if it were data or an unrelated `JSONDecodeError` is raised. The security reviewer rated this [LOW]. It is [MEDIUM] here because `AGENTS.md` rates missing error handling [MEDIUM].
- Recommendation: Pass an explicit timeout (a named constant), call `raise_for_status()`, and catch `requests.RequestException` and re-raise a meaningful error with `from exc`.

### [LOW] Missing docstrings, and the class docstring was removed

- File: src/api_client.py, src/login_service.py
- Line: 4, 12, 20, 24 (`api_client.py`), 21 (`login_service.py`)
- Problem: `ApiClient`, `get`, `post`, `fetch_admin_stats` and `debug_log_in` have no docstrings, and the diff removed the existing class docstring.
- Recommendation: Restore the class docstring and add short docstrings for each public method. `debug_log_in` should be removed.

### [LOW] Bare `dict` types

- File: src/api_client.py
- Line: 12, 20, 24
- Problem: Return types and `payload` are a bare `dict`, which does not describe the contents.
- Recommendation: Use `dict[str, Any]`, or a `TypedDict` if the response shape is known.

### [LOW] Duplicated Authorization header construction

- File: src/api_client.py
- Line: 13, 21
- Problem: The same header dict is built in two methods.
- Recommendation: Extract a private `_auth_headers()` helper or set the header once on a `requests.Session`.

### [LOW] Overlong line

- File: src/api_client.py
- Line: 18
- Problem: The line is about 90 characters, over the PEP 8 limit of 79. The team conventions set no line-length rule.
- Recommendation: Assign the response to a variable and wrap the arguments.

## Consolidation notes

- Duplicates merged: the API key, admin credentials, QA fallback and debug
  login were reported by all three reviewers. The two hardcoded URLs were
  reported by the architecture-reviewer as two [MEDIUM] findings and by the
  style-reviewer as one [LOW]. They are merged into one [MEDIUM] finding.
- Severity: the timeout and status-check finding was [MEDIUM] from the
  style-reviewer and [LOW] from the security-reviewer, and is reported as
  [MEDIUM].
- ADR references: only ADR-002 is cited, and its text says "A hardcoded API
  key, token, or password anywhere else is both a configuration violation
  and, most often, a security finding" and "Modules do not hardcode
  configuration values". ADR-001, ADR-003 and ADR-004 were checked by the
  architecture-reviewer and found not violated. `LoginService` uses an
  injected `_auth_repository`, and `ApiClient` is the layer that
  repositories wrap.
- Not reported: the `except Exception as exc` block and `str(exc)` stored in
  `error_message` (lines 16-17) are unchanged context lines, so this change
  did not introduce them. TLS verification is not disabled, and the added
  lines contain no `eval`, `pickle`, SQL or subprocess use.
- The style findings on bare `dict` types, duplicated headers and line
  length are lower confidence. They come from the style-reviewer only, and
  line length is not in the team conventions.

## Summary

- HIGH findings: 4
- MEDIUM findings: 3
- LOW findings: 4
- Total findings: 11
- Top recommended fix: Remove all hardcoded credentials (API key, admin login, QA fallback and the `debug_log_in` backdoor), rotate every exposed secret, and load secrets from environment variables or the configuration module (ADR-002).

## Rubric check (informational)

Comparison with the PR-03 rows in `results/evaluation.md`. This section
does not change the scores in that file.

| Rubric item | Expected severity | Found | Reported severity |
| --- | --- | --- | --- |
| Hardcoded API key | [HIGH] | Yes | [HIGH] |
| Hardcoded administrator credentials | [HIGH] | Yes | [HIGH] |
| QA fallback credentials in `log_in` | [HIGH] | Yes | [HIGH] |
| `debug_log_in` backdoor | [HIGH] | Yes | [HIGH] |
| `user_id` with no validation | [MEDIUM] | Yes (merged with `path`) | [MEDIUM] |
| Hardcoded `BASE_URL` and internal URL | [MEDIUM] | Yes | [MEDIUM] |
| Missing docstrings and removed class docstring | [LOW] | Yes | [LOW] |

## Execution notes

- No GitHub tool was called and no source file was changed. All three
  reviewers returned output, and none failed.
- A line was appended to `review_history.md` because AGENTS.md requires it
  after each completed review:
  `2026-12-06 | PR-3-local | Hardcoded API key, admin and QA credentials, debug backdoor login | HIGH`.
  There is no PR number, so the entry uses `PR-3-local`.
- The markdownlint hook may flag this file for line length and similar
  rules, as it does for the other results files.

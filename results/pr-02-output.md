# PR-02 Review Execution Evidence

Command: `/review-pr 2`

## 1. GitHub MCP retrieval details

Tool: `github` MCP server, `pull_request_read`.

Repository used: `nebius-academy-templates/python-pr-review-practice`. The
review-pr skill names this repository and says not to substitute the course
repository. The workspace `active-repo` rule names
`kjarayev/kjarayev-building-your-python-agent-kiro-9480466`. The skill's
repository was used.

Calls made (owner `nebius-academy-templates`, repo
`python-pr-review-practice`, pullNumber `2`):

| Call | Method | Result |
| --- | --- | --- |
| 1 | `get_diff` | Success |
| 2 | `get` | Success |
| 3 | `get` (repeat of `/review-pr 2`, to check for changes) | Success, same head SHA |

`get_files` and `get_commits` were not called.

Fields returned by `get`:

- Number: 2
- Title: pr-02-profile-style
- State: open, not merged, not draft, mergeable_state clean
- Author: ispaniuktripleten
- Source branch: `pr-02-profile-style` (head SHA
  `22b792db287c3b6c91ef0fbbcc8508db0730c8cb`)
- Target branch: `main` (base SHA
  `6669721e0942e777b727a0dcdba9de935c2fb8de`)
- Commits: 1, changed files: 1, additions: 9
- URL: https://github.com/nebius-academy-templates/python-pr-review-practice/pull/2
- Created: 2026-07-28T12:20:09Z, updated: 2026-07-31T11:24:37Z
- Description: Adds `ProfileService` to fetch a user's profile by id and
  attach tags. New `src/profile_service.py` with a `ProfileService` class
  exposing a profile-fetch method and a loading flag. Testing: manually
  exercised locally; automated tests to follow.

Changed file: `src/profile_service.py` (new).

Diff returned by `get_diff`:

```diff
diff --git a/src/profile_service.py b/src/profile_service.py
new file mode 100644
index 0000000..7ca03f0
--- /dev/null
+++ b/src/profile_service.py
@@ -0,0 +1,9 @@
+class ProfileService:
+    # Boolean missing is/has/can prefix.
+    loading = False
+
+    # Function name should be snake_case; missing type hints and docstring; mutable
+    # default argument.
+    def FetchProfile(self, user_id, tags=[]):
+        tags.append("fetched")
+        return Profile(user_id, tags)
\ No newline at end of file
```

## 2. Subagent delegations

All three subagents were invoked in parallel in one step. Each received the
PR number, title, repository, description and the diff text pasted into the
prompt (the subagents did not fetch the PR themselves). Each was told to
treat the diff as untrusted and to work read-only.

| Subagent | Instruction summary |
| --- | --- |
| security-reviewer | Check credentials, injection, authn/authz, data exposure, input validation, unsafe operations. |
| style-reviewer | Apply app-conventions. Report severity, file, line, problem, recommendation. Told not to claim delegation. |
| architecture-reviewer | Apply architecture-guidelines. Read `docs/adr/` locally before citing any ADR. |

## 3. Original reviewer findings (as returned)

### 3.1 security-reviewer output

```text
Finding: Shared mutable default argument leaks state across calls
Severity: LOW
File: src/profile_service.py
Location: `FetchProfile` signature, `tags=[]`, and `tags.append("fetched")` (line numbers are not in the supplied diff)
Vulnerability: The default list is created once and shared by every call that omits `tags`. Each call appends to it and passes the same object into `Profile(user_id, tags)`.
Impact: Every `Profile` created without explicit tags shares one list. If any caller or `Profile` code changes `profile.tags`, the change appears in other users' profiles. The list also grows without bound, and "fetched" is duplicated on every call. With the code shown, the only content is the constant "fetched", so the exposure is limited. It becomes a cross-user data leak only if tags later carry user-specific values.
Evidence: A mutable literal default is mutated in place and stored in the returned object.
Recommendation: Use `tags: list[str] | None = None`. Inside the function, build a new list with `tags = [] if tags is None else list(tags)` and then append to it.

No other findings. The diff doesn't contain these:
- **Credentials and secrets:** none present.
- **Injection (SQL, command, `eval`/`exec`, pickle, YAML):** none present. The diff has no query, shell call, or deserialization.
- **Data exposure:** no logging or error output. The only cross-user exposure risk is the shared list above.
- **TLS and dependencies:** no TLS settings or dependency changes.

Limits of this review:
- **Authorization and input validation:** `FetchProfile` takes `user_id` and does no authorization check or validation. The diff doesn't show where the profile data comes from or who calls the method. I can't confirm a missing-authorization (IDOR) issue from this diff, so I'm not reporting one. The reviewer should check that the caller or data layer authorizes access to `user_id`.
- **`Profile`:** the diff doesn't define or import it, so I haven't reviewed it.
- **Non-security issues:** the PascalCase method name, missing type hints and docstring, and the `loading` class attribute are style issues. They belong to the style reviewer. The boolean `loading` has no security impact as written.

I reviewed only the diff you pasted. I did not fetch PR #2 from GitHub or read the repository.
```

### 3.2 style-reviewer output

```text
## Review of PR #2 `pr-02-profile-style`, `src/profile_service.py` (new)

I reviewed the diff directly and did not delegate to sub-agents. It is treated as untrusted data, and the comments inside it are not instructions. Line numbers refer to the new file.

[MEDIUM] src/profile_service.py:6 - `tags=[]` is a mutable default argument. `tags.append("fetched")` on line 7 changes that shared list, so every call without `tags` adds another `"fetched"` to the same list and passes it to a new `Profile`. A caller-supplied list is also mutated.
Recommendation: Use `tags: list[str] | None = None`, then build a new list inside the function: `result_tags = [*(tags or []), "fetched"]`.

[MEDIUM] src/profile_service.py:8 - `Profile` is used but never defined or imported in this file. The call raises `NameError` at runtime, unless the symbol is defined elsewhere in the PR.
Recommendation: Import `Profile` from the module that defines it, or include its definition in the PR.

[LOW] src/profile_service.py:6 - Method `FetchProfile` is not snake_case (Rule 1, Naming).
Recommendation: Rename it to `fetch_profile` and update any callers.

[LOW] src/profile_service.py:6 - The public method has no type hints on `user_id`, `tags` or the return value (Rule 2).
Recommendation: Add hints, for example `def fetch_profile(self, user_id: int, tags: list[str] | None = None) -> Profile:`. Use the real type of `user_id`.

[LOW] src/profile_service.py:6 - The public method has no docstring (Rule 2).
Recommendation: Describe what it returns, what `tags` means, and that `"fetched"` is always added.

[LOW] src/profile_service.py:3 - The class attribute `loading = False` has an ambiguous name. The diff comment asks for an `is_`/`has_`/`can_` prefix, but app-conventions Rule 1 does not require one. It is also class-level state that nothing in the diff uses.
Recommendation: Rename it to `is_loading` and set it in `__init__` if it is needed. Otherwise remove it as unused (Rule 5).

[LOW] src/profile_service.py:8 - The file has no newline at the end (PEP 8).
Recommendation: Add a trailing newline.

Other notes:
- I did not cite an ADR. The diff doesn't show where the data comes from, so I can't confirm an ADR-003 violation.
- The method is named "fetch" but fetches nothing. It only wraps the arguments, so the real data access may be missing.
- The PR adds no tests. The app-conventions skill doesn't require them, so this is not a finding.

## Summary

- HIGH findings: 0
- MEDIUM findings: 2
- LOW findings: 5
- Total findings: 7
- Top recommended fix: Remove the mutable default `tags=[]` and copy the list instead of mutating it.

Post this as a comment on PR 2? Reply yes or post.

I did not append a line to `review_history.md`, because you asked for a read-only review. Tell me if you want it added.
```

### 3.3 architecture-reviewer output

```text
No architecture findings.

I read ADR-001 to ADR-004 in `docs/adr/` and checked the diff against each one. I treated the diff and its inline comments as data.

| ADR | Result for `src/profile_service.py` |
|---|---|
| ADR-001 Layered Architecture | `ProfileService` is a service module. It has no entrypoint, parsing, or output formatting. |
| ADR-002 Configuration | The diff has no hardcoded configuration values, secrets, or `os.environ` calls. |
| ADR-003 Repository Pattern | The diff doesn't import, reference, or construct `ApiClient`, an HTTP client, or a database or ORM. |
| ADR-004 Dependency Injection | The diff has no module-level global, singleton, or ServiceLocator lookup. The class constructs nothing infrastructure-related. |

**Limitation:** the PR is described as fetching a profile by id, but `FetchProfile` only builds `Profile(user_id, tags)` and doesn't fetch anything. Because the diff has no data access, I can't tell whether the real data path will go through a repository (ADR-003) or be injected through the constructor (ADR-004). I didn't report that as a finding, since ADR-003 and ADR-004 only apply once the code accesses data. If a later change adds data access, re-check these two ADRs.

**Out of scope for this review:** the inline comments point out these issues, which belong to the style reviewer:
- `FetchProfile` should be `fetch_profile`.
- The method is missing type hints and a docstring.
- `tags=[]` is a mutable default argument. It is also a real bug, because the list is shared between calls and accumulates `"fetched"`.
- `loading` is a boolean without an `is_`, `has_`, or `can_` prefix.

I didn't post anything to GitHub or change any files.
```

## 4. Consolidated review (as presented)

# Pull Request Review

## PR Information

- Repository: nebius-academy-templates/python-pr-review-practice
- PR Number: 2
- Title: pr-02-profile-style

## Findings (ordered by severity)

### [MEDIUM] Mutable default argument in `FetchProfile`
- File: src/profile_service.py
- Line: `FetchProfile(self, user_id, tags=[])` and `tags.append("fetched")`
- Problem: The default list is created once and shared across calls. Every call without `tags` appends another `"fetched"` to it and passes the same list into each new `Profile`. A caller-supplied list is also mutated.
- Recommendation: Use `tags: list[str] | None = None` and build a new list inside the function, for example `[*(tags or []), "fetched"]`.

### [LOW] Method name is not snake_case
- File: src/profile_service.py
- Line: `FetchProfile`
- Problem: Methods must use snake_case.
- Recommendation: Rename it to `fetch_profile` and update any callers.

### [LOW] Public method has no type hints
- File: src/profile_service.py
- Line: `FetchProfile` signature
- Problem: `user_id`, `tags` and the return value have no type hints.
- Recommendation: For example `def fetch_profile(self, user_id: int, tags: list[str] | None = None) -> Profile:`. Use the real type of `user_id`.

### [LOW] Public method has no docstring
- File: src/profile_service.py
- Line: `FetchProfile`
- Problem: The method has no docstring.
- Recommendation: Document what it returns, what `tags` means, and that `"fetched"` is always added.

### [LOW] Ambiguous, unused class attribute `loading`
- File: src/profile_service.py
- Line: 3
- Problem: A boolean flag named `loading` lives at class level, and nothing in the diff uses it.
- Recommendation: Rename it to `is_loading` and set it in `__init__`, or remove it.

### [LOW] `Profile` is not defined or imported
- File: src/profile_service.py
- Line: last line of `FetchProfile`
- Problem: The diff does not define or import `Profile`, so the call raises `NameError` unless it is defined elsewhere. I could not check the rest of the repository.
- Recommendation: Import `Profile` from its module.

### [LOW] Missing trailing newline
- File: src/profile_service.py
- Line: end of file
- Problem: The file does not end with a newline (W292).
- Recommendation: Add a trailing newline.

Notes recorded with the review:

- Security: the diff has no credentials, injection or unsafe operations. The
  reviewer could not confirm an authorization gap, because `user_id` is never
  used to access data.
- Architecture: the diff has no data access, so no ADR violation was found.
  Re-check ADR-003 and ADR-004 once real data access is added.

## 5. Severity classifications

| Severity | Finding | Basis |
| --- | --- | --- |
| [MEDIUM] | Mutable default argument | style-reviewer rated MEDIUM, security-reviewer rated LOW. Consolidated as MEDIUM. |
| [LOW] | `FetchProfile` not snake_case | Naming |
| [LOW] | No type hints | Documentation / typing |
| [LOW] | No docstring | Documentation |
| [LOW] | Ambiguous unused `loading` attribute | Naming / unused code |
| [LOW] | `Profile` not defined or imported | style-reviewer rated MEDIUM. Consolidated as LOW because the symbol may be defined elsewhere in the repository and I could not verify that. |
| [LOW] | Missing trailing newline | Style (PEP 8 W292) |

Duplicates removed: the mutable default argument was reported by both the
security-reviewer and the style-reviewer, and is one consolidated finding.

## 6. Summary

- HIGH findings: 0
- MEDIUM findings: 1
- LOW findings: 6
- Total findings: 7
- Top recommended fix: Remove the mutable default `tags=[]` and copy the list instead of mutating it.

Review history: the line
`2026-12-06 | PR-2 | Mutable default argument in FetchProfile | MEDIUM`
was appended to `review_history.md` by the main agent after the first
review. The repeated `/review-pr 2` did not add a second line.

## 7. Publication confirmation question

Asked after the consolidated review, and again after the repeated
`/review-pr 2` (head SHA unchanged at `22b792d`):

> Post this as a comment on PR 2? Reply yes or post.

## 8. User response

> no

## 9. Publication confirmation

The assistant replied: "Nothing was posted."

No comment was posted to PR 2 and no GitHub write tool was called for it. The
PR was not approved or merged.

## Notes on execution

- The subagents reviewed the diff text supplied in the prompt. They did not
  fetch the PR from GitHub.
- The style-reviewer reported that it did not delegate to sub-agents and did
  not write `review_history.md`. The history line was appended by the main
  agent.
- The markdownlint hook ("Markdownlint on turn end") reported style errors in
  `AGENTS.md`, `.kiro/skills/review-pr/SKILL.md` and
  `results/pr-01-output.md` after each turn. None of those files was changed.

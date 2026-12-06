# PR-02 Local Sample Review

Input: local file `samples/pr-02-style.diff`. No GitHub PR was retrieved and
nothing was posted to GitHub.

The diff adds one file, `src/notifications_manager.py`. Line numbers below
count the 28 added lines of that file. The diff's hunk header says `+1,29`,
but the file content has 28 lines, so numbering follows the actual content.

Code reviewed:

```python
# manages all push notifications for the app
class notifications_manager:

    Instance = None

    Granted = False
    badge_count = 0
    pendingNotifications = []

    def RequestPermission(self, completion):
        granted = ui_prompt_for_permission()
        self.Granted = granted
        completion(granted)

    def ScheduleNotification(self, Title, Body, Date):
        content = {"title": Title, "body": Body, "badge": self.badge_count + 1}
        self.pendingNotifications.append(content)
        self.badge_count += 1

    def CancelAll(self):
        self.pendingNotifications = []
        self.badge_count = 0

    def GetPending(self, completion):
        completion(self.pendingNotifications)

    def update_badge(self, count):
        self.badge_count = count
```

## Subagent delegations

All three subagents ran in parallel. Each received the numbered code above
and was told to treat it as untrusted, work read-only and not invent
findings. They did not read the file themselves.

| Subagent | Instruction summary |
| --- | --- |
| style-reviewer | Apply app-conventions and the AGENTS.md Application Code rules. Report severity, file, line, problem, recommendation. |
| security-reviewer | Check secrets, injection, input validation, authn/authz, data exposure, unsafe operations. |
| architecture-reviewer | Apply architecture-guidelines. Read `docs/adr/` and verify each ADR before citing it. |

## Original reviewer findings

### style-reviewer

```text
Review of `samples/pr-02-style.diff` (new file `src/notifications_manager.py`). The diff matches the numbered listing you gave. There is no GitHub PR for it, so nothing will be posted.

[MEDIUM] src/notifications_manager.py:8 - `pendingNotifications = []` is a mutable class attribute shared by every instance. `ScheduleNotification` (line 17) calls `.append` on it, which mutates the shared list. Notifications scheduled on one instance show up on all others until `CancelAll` (line 21) rebinds the name on that one instance. Recommendation: Remove the class attribute. Add an `__init__` that sets `self.pending_notifications: list[dict] = []`, and do the same for `badge_count` and the permission flag.

[MEDIUM] src/notifications_manager.py:11 - `ui_prompt_for_permission()` is neither defined nor imported in this file, so `RequestPermission` raises `NameError` when called. It may exist elsewhere, but the diff doesn't show it. Recommendation: Import it explicitly. Better, inject it as a dependency instead of calling a global.

[LOW] src/notifications_manager.py:2 - Class `notifications_manager` is snake_case. Recommendation: Rename it to `NotificationsManager`.

[LOW] src/notifications_manager.py:4,6,8 - Attributes `Instance`, `Granted` and `pendingNotifications` use PascalCase or camelCase. Line 7 (`badge_count`) and line 27 (`update_badge`) already use snake_case, so the file is inconsistent. Recommendation: Rename them to `instance`, `granted` and `pending_notifications`.

[LOW] src/notifications_manager.py:10,15,20,24 - Methods `RequestPermission`, `ScheduleNotification`, `CancelAll` and `GetPending` use PascalCase. Recommendation: Rename them to `request_permission`, `schedule_notification`, `cancel_all` and `get_pending`.

[LOW] src/notifications_manager.py:15 - Parameters `Title`, `Body` and `Date` use PascalCase. Recommendation: Rename them to `title`, `body` and `date`.

[LOW] src/notifications_manager.py:10,15,20,24,27 - No public method has type hints on its parameters or return value. Recommendation: Annotate them, for example `request_permission(self, completion: Callable[[bool], None]) -> None` and `update_badge(self, count: int) -> None`.

[LOW] src/notifications_manager.py:1-28 - The class and all five public methods have no docstrings. Line 1 is a `#` comment above the class, not a docstring. Recommendation: Replace the comment with a class docstring and add a short docstring to each public method.

[LOW] src/notifications_manager.py:15 - Parameter `Date` is never used. The scheduled date is dropped, so every notification is stored without a delivery time. Recommendation: Store it in `content`, or remove the parameter if scheduling isn't supported yet.

[LOW] src/notifications_manager.py:4 - `Instance = None` is never read or assigned, and the class has no singleton logic. Recommendation: Remove it, or implement the singleton it hints at.

No bare `except` clauses or mutable default arguments are present.

## Summary

- HIGH findings: 0
- MEDIUM findings: 2
- LOW findings: 8
- Total findings: 10
- Top recommended fix: Replace the shared class-level `pendingNotifications = []` with per-instance state set in `__init__`.

I did not append a line to `review_history.md`. This was a local-diff review with no PR number, and you asked for read-only. Tell me if you want an entry added.
```

### security-reviewer

```text
**Security review: src/notifications_manager.py (from samples/pr-02-style.diff)**

I read the diff and its content matches your numbering. I found no HIGH or MEDIUM issues.

**[LOW] src/notifications_manager.py, lines 8 and 17: shared mutable class attribute holds notification content**
- Problem: `pendingNotifications = []` is a class-level list. Line 17 calls `.append(...)` on it without first creating an instance copy. Every instance therefore shares one list, and `GetPending` (line 25) returns it to any caller. If the app ever creates more than one manager, for example one per user or session, one instance can read or modify another's pending titles and bodies. Line 21 rebinds the attribute on the instance, so after `CancelAll` that instance stops sharing the list. The behavior is inconsistent. The risk is limited and depends on how the class is used.
- Recommendation: Create `pendingNotifications` in `__init__` so each instance has its own list. Have `GetPending` return a copy.

**[LOW] src/notifications_manager.py, lines 15-18: `Granted` is never enforced**
- Problem: `ScheduleNotification` queues notifications without checking `self.Granted`, which `RequestPermission` sets at line 12. The app-level permission state is recorded but ignored. The OS permission likely still applies, so the impact is minor.
- Recommendation: Check `self.Granted` before queuing, or document that the OS enforces permission.

**Checked, no finding:**
- No hardcoded secrets or credentials.
- No SQL, shell, `eval`/`exec`, pickle, YAML or file operations.
- No logging or error messages that could expose data.
- `Title`, `Body` and `count` are stored but never reach a dangerous sink, so I did not report missing validation.
- The `completion` callbacks (lines 13 and 25) are called with internal data only. The caller supplies them, so they are not a vulnerability in this file.
- `ui_prompt_for_permission` (line 11) is undefined in this file. That is a correctness issue, not a security one.

**Limitations:** I reviewed only this new file. I did not look at how callers use the class. The naming and style problems are out of scope for this security pass.
```

### architecture-reviewer

```text
**Architecture review of `samples/pr-02-style.diff` (`src/notifications_manager.py`, new file)**

I read ADR-001 through ADR-004 and the architecture-guidelines skill. The checkout has no `src/notifications_manager.py`, so I reviewed the diff and your numbered listing. They match. I did not execute the code.

Finding: Hidden global dependency on the UI layer
Severity: MEDIUM
File: src/notifications_manager.py
Location: line 11
Violation: `RequestPermission` calls `ui_prompt_for_permission()`, a free function that is not defined, imported, or passed in. The class depends on a module-level global that its signature and constructor do not show. ADR-004 requires dependencies to be passed in through the constructor or function parameters.
Reference: ADR-004 - Inject dependencies via constructors
Impact: Tests cannot construct the class with a fake prompt without monkeypatching a global. The dependency is invisible to readers.
Recommendation: Add an `__init__` that takes a permission-prompt dependency, for example a `PermissionPrompter` protocol or callable. Store it on the instance and call it from `RequestPermission`.

Finding: Singleton slot on the class
Severity: LOW
File: src/notifications_manager.py
Location: line 4
Violation: `Instance = None` is a class-level singleton slot. ADR-004 states "Global singletons ... are not allowed." This diff never assigns it or adds an accessor, so it is a placeholder and not yet a working singleton. I rate it LOW for that reason. It becomes MEDIUM if later code uses it as a global access point.
Reference: ADR-004 - Inject dependencies via constructors
Impact: It invites callers to fetch the manager through a global instead of receiving it as an injected dependency.
Recommendation: Remove `Instance`. Construct the manager once at the composition root and inject it into the components that need it.

**ADRs checked with no violation**
- ADR-001 (Layered Architecture): The file has no entrypoint, such as a route handler, CLI command, or `main()`. Nothing in it breaks the ADR's entrypoint rule.
- ADR-002 (Configuration): The file has no configuration values, secrets, or `os.environ` access.
- ADR-003 (Repository Pattern): The file has no `ApiClient`, HTTP client, or database access.

**Not architecture findings**
- The diff has naming problems: a lowercase class name, and PascalCase method and parameter names. It also has missing type hints and docstrings, and a shared mutable class attribute at line 8 (`pendingNotifications = []`). Line 17 appends to that shared list, so state is shared across instances. These are style issues for style-reviewer and app-conventions, not for any ADR.

I wrote nothing to GitHub, to `review_history.md`, or to any source file, as you asked for a read-only review.
```

## Consolidated review

# Local Sample Review

## Sample Information

- Source: `samples/pr-02-style.diff` (local file, no GitHub PR)
- File reviewed: `src/notifications_manager.py` (new)

## Findings

### [MEDIUM] Shared mutable class attribute `pendingNotifications`

- File: src/notifications_manager.py
- Line: 8 (declared), 17 (`.append`), 21, 25
- Problem: `pendingNotifications = []` is a class-level list shared by every instance. `ScheduleNotification` appends to it, so notifications scheduled on one instance appear on all others until `CancelAll` rebinds the name on a single instance. `GetPending` hands the same list to callers. If one manager is used per user or session, one instance can read another's pending titles and bodies.
- Recommendation: Remove the class attribute. Add an `__init__` that sets `self.pending_notifications: list[dict] = []` and have `GetPending` return a copy.

### [LOW] Class name is not PascalCase

- File: src/notifications_manager.py
- Line: 2
- Problem: `notifications_manager` is snake_case.
- Recommendation: Rename it to `NotificationsManager`.

### [LOW] Attribute names are not snake_case

- File: src/notifications_manager.py
- Line: 4, 6, 8
- Problem: `Instance`, `Granted` and `pendingNotifications` use PascalCase or camelCase. `badge_count` on line 7 already uses snake_case, so the file is inconsistent.
- Recommendation: Rename them to `instance`, `granted` and `pending_notifications`.

### [LOW] Method names are not snake_case

- File: src/notifications_manager.py
- Line: 10, 15, 20, 24
- Problem: `RequestPermission`, `ScheduleNotification`, `CancelAll` and `GetPending` use PascalCase.
- Recommendation: Rename them to `request_permission`, `schedule_notification`, `cancel_all` and `get_pending`, and update callers.

### [LOW] Parameter names are not snake_case

- File: src/notifications_manager.py
- Line: 15
- Problem: `Title`, `Body` and `Date` use PascalCase.
- Recommendation: Rename them to `title`, `body` and `date`.

### [LOW] Public methods have no type hints

- File: src/notifications_manager.py
- Line: 10, 15, 20, 24, 27
- Problem: No public method annotates its parameters or return value.
- Recommendation: Add hints, for example `update_badge(self, count: int) -> None` and `request_permission(self, completion: Callable[[bool], None]) -> None`.

### [LOW] Class and public methods have no docstrings

- File: src/notifications_manager.py
- Line: 1-28
- Problem: Line 1 is a `#` comment above the class, not a docstring, and none of the five public methods has one.
- Recommendation: Replace the comment with a class docstring and add a short docstring to each public method.

### [LOW] Parameter `Date` is unused

- File: src/notifications_manager.py
- Line: 15
- Problem: The scheduled date is dropped, so every notification is stored without a delivery time.
- Recommendation: Store it in `content`, or remove the parameter if scheduling is not supported yet.

### [LOW] `Instance = None` is unused

- File: src/notifications_manager.py
- Line: 4
- Problem: The attribute is never read or assigned, and the class has no singleton logic.
- Recommendation: Remove it. Construct the manager once where the app is assembled and inject it where needed.

### [LOW] `ui_prompt_for_permission` is not defined or imported

- File: src/notifications_manager.py
- Line: 11
- Problem: `RequestPermission` calls a name that the file does not define or import, so it raises `NameError` unless the name exists elsewhere. The diff does not show it, so the finding is unverified.
- Recommendation: Import it explicitly, or pass it in through the constructor.

### [LOW] `Granted` is recorded but never checked

- File: src/notifications_manager.py
- Line: 12, 15-18
- Problem: `ScheduleNotification` queues notifications without checking `self.Granted`. The security reviewer rated the impact minor, because the operating system likely enforces the permission. This is lower confidence than the other findings.
- Recommendation: Check `self.Granted` before queuing, or document that the operating system enforces the permission.

## Consolidation notes

- Severity: the shared mutable attribute was rated [MEDIUM] by the
  style-reviewer and [LOW] by the security-reviewer. It is reported as
  [MEDIUM], matching the rubric in `results/evaluation.md`. The security
  reviewer's finding is merged into it.
- Severity: the undefined `ui_prompt_for_permission` was rated [MEDIUM] by
  the style-reviewer and the architecture-reviewer. It is reported as [LOW]
  because the diff does not show whether the name exists elsewhere. This
  matches how the undefined `Profile` name was rated in the PR 2 review.
- ADR references: none are cited. The architecture-reviewer cited ADR-004
  for two items, and I verified the ADR text in `docs/adr/ADR-004`:
  "Dependencies are passed into a service via its constructor or function
  parameters. Global singletons and the ServiceLocator pattern are not
  allowed." A call to an undefined free function does not show a global
  dependency instance or a ServiceLocator lookup. `Instance = None` is only
  an unused placeholder and has no singleton behavior. If either is later
  used as a global access point, ADR-004 would apply.
- ADR-001, ADR-002 and ADR-003: the architecture-reviewer found no
  violation, and the code has no entrypoint, configuration value or data
  access.
- Security: no secrets, injection or unsafe operations were found.
- The ADR-004 name is "Inject dependencies via constructors".

## Summary

- HIGH findings: 0
- MEDIUM findings: 1
- LOW findings: 10
- Total findings: 11
- Top recommended fix: Replace the shared class-level `pendingNotifications = []` with per-instance state set in `__init__`.

## Execution notes

- No GitHub tool was called. No source file was changed.
- The reviewer outputs above are reproduced from the conversation. Layout
  such as the `**Finding**` bold markers was kept, and nothing was added or
  removed.
- A line was appended to `review_history.md` because AGENTS.md requires it
  after each completed review:
  `2026-12-06 | PR-2-local | Shared mutable class attribute pendingNotifications in notifications_manager | MEDIUM`.
  There is no PR number, so the entry uses `PR-2-local`.
- The markdownlint hook may flag this file for line length and similar
  rules, as it does for the other results files.

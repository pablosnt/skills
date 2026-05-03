---
name: rekono-unit-test
description: Create backend unit tests for the Rekono Django REST API. Use this skill whenever the user asks to write tests, add test coverage, or test a viewset, endpoint, feature, serializer, or parser in the Rekono backend. Also use for stats endpoints, custom ViewSet actions (/fix/, /repeat/, /members/, etc.), and permission-level testing. Trigger on phrases like "add tests for", "write unit tests", "test coverage for", "test the X endpoint", "test X viewset", or "create tests for X feature".
---

# Rekono Unit Test Creator

A skill for writing backend unit tests for the Rekono offensive security platform, using the established test framework in `tests/framework/`.

## Test framework overview

All tests extend one of these base classes from `tests/framework/__init__.py`:

| Base class | Use when |
|-----------|----------|
| `ApiTest` | ViewSet or endpoint that operates on project-scoped data (targets, tasks, findings, notes, etc.) |
| `ApiTestNoData` | ViewSet that works without project context (users, wordlists, settings, security/auth) |
| `ParserTest` | Tool output parser |
| `QueueTest` | Task queue operations |

Every test class must also inherit from Django's `TestCase`:
```python
class MyTest(ApiTest, TestCase):
    ...
```

Import: `from tests.framework import ApiTest, ApiTestNoData, ParserTest, QueueTest`

## Step 1 — Read the code being tested

Before writing a single test line, read:
- `<app>/views.py` — ViewSet permissions, queryset filters, custom actions
- `<app>/serializers.py` — field validation and write behaviour
- `<app>/models.py` — field constraints, `__str__`, validators
- `<app>/filters.py` — filterset fields (for query-param test cases)
- `<app>/urls.py` — registered endpoints and routers

This matters because test cases must mirror real permission classes, real validator messages, and real response shapes. Guessing produces tests that pass for the wrong reasons.

## Step 2 — Choose the right base class and set class attributes

```python
class MyFeatureTest(ApiTest, TestCase):        # or ApiTestNoData
    endpoint = "/api/my-feature/"              # trailing slash required
    expected_string = "the __str__ value"      # used by test_string()
    data = [SetupProject()]                    # controls DB state; see below
    cases = [...]                              # list of test case instances

    @cached_property
    def object(self) -> MyModel:               # for test_string()
        return MyModel.objects.first()
```

### When to use `ApiTestNoData` vs `ApiTest`

- `ApiTestNoData` — entity is not tied to a project (e.g., `Wordlist`, `User`, `Settings`). No `SetupProject` data.
- `ApiTest` — entity lives inside a project (e.g., `Target`, `Task`, `OSINT`, `Note`). Inherits `data = [SetupProject()]`.

### `SetupProject` — controlling DB state

Import: `from tests.framework.data import SetupProject`

`SetupProject` creates a full project hierarchy. Every keyword argument defaults to producing one entity of that type; pass `None`-equivalent empty list to skip a level, or a list of field-override dicts to create multiple variants:

```python
SetupProject(
    targets_and_tasks=2,          # 2 targets and 2 tasks per project
    executions_per_task=3,        # 3 executions per task
    hosts_fields=[                # 2 host variants per execution
        {"os_type": HostOS.LINUX},
        {"os_type": HostOS.WINDOWS},
    ],
    vulnerabilities_fields=[
        {"severity": Severity.CRITICAL},
        {"severity": Severity.MEDIUM, "is_fixed": True},
    ],
    # Other finding levels: osint_fields, ports_fields, paths_fields,
    # technologies_fields, credentials_fields, exploits_fields
)
```

Multiple `SetupProject()` instances in `data` create multiple separate projects:
```python
data = [
    SetupProject(1, 0),   # project #1: 1 target, 0 executions
    SetupProject(6, 0),   # project #2: 6 targets, 0 executions
]
```

`self.project` (first project), `self.target`, `self.task`, `self.execution`, `self.host`, `self.port`, etc. are set to `Model.objects.first()` after setup.

## Step 3 — Write test cases

Test cases are dataclass instances listed in `cases`. The test runner calls each one in order, wrapping each in `transaction.atomic()` so they don't bleed into each other.

Import: `from tests.framework.cases import ApiTestCase, PostApiTestCase, PutApiTestCase, DeleteApiTestCase, CustomApiTestCase, ParserTestCase`

### Core case types

```python
ApiTestCase(executors, status_code=200, data=None, expected=None, endpoint="{endpoint}", format="json")
PostApiTestCase(executors, status_code=201, data=None, expected=None, endpoint="{endpoint}", format="json")
PutApiTestCase(executors, status_code=200, data=None, expected=None, endpoint="{endpoint}", format="json")
DeleteApiTestCase(executors, status_code=204, data=None, expected=None, endpoint="{endpoint}", format="json")
CustomApiTestCase(executors, status_code=200, data=None, expected=None, endpoint="{endpoint}", method="GET")
```

### Executor values — who runs the request

| Value | Meaning |
|-------|---------|
| `[Role.ADMIN]` | All Admin-role users |
| `[Role.AUDITOR]` | All Auditor-role users |
| `[Role.READER]` | All Reader-role users |
| `["admin1"]` | The specific user `admin1` (project owner/member) |
| `["admin2"]` | A specific user who is NOT a project member |
| `["members"]` | All project members: `admin1`, `auditor1`, `reader1` |
| `["not_members"]` | All non-members: `admin2`, `auditor2`, `reader2` |
| `[None]` | Anonymous (no authentication) |
| Multiple in list | Each executor runs the case independently |

Users created by `setup_users()`: `admin1`, `admin2` (Role.ADMIN), `auditor1`, `auditor2` (Role.AUDITOR), `reader1`, `reader2` (Role.READER).

Project members (added via `project.members.set(self.members)`): `admin1`, `auditor1`, `reader1`.

### Endpoint shortcuts

`"{endpoint}"` expands to `self.endpoint` (the class-level base endpoint). For sub-paths:
- `endpoint="1"` → `/api/my-feature/1/`
- `endpoint="1/fix/"` → `/api/my-feature/1/fix/`
- `endpoint="{endpoint}?param=value"` → `/api/my-feature/?param=value`
- `endpoint="/api/other/1"` → absolute path (no base endpoint prepended)

### `expected` — partial response assertion

`expected` performs a deep partial match. Only the keys you list are checked; extra keys in the response are ignored. Nested dicts and lists work recursively:

```python
expected={"id": 1, "name": "test", "owner": {"id": 1, "username": "admin1"}}
expected=[{"id": 2}, {"id": 1}]   # checks ordering and count
```

## Step 4 — Standard test case sequences

These patterns cover the most common scenarios. Adapt them to the actual permissions in the ViewSet.

### CRUD ViewSet (project-scoped entity)

```python
from functools import cached_property

from django.test import TestCase

from myapp.models import MyModel
from security.authorization.roles import Role
from tests.framework import ApiTest
from tests.framework.cases import ApiTestCase, DeleteApiTestCase, PostApiTestCase, PutApiTestCase
from tests.framework.data import SetupProject

# pytype: disable=wrong-arg-types

entity1 = {"name": "alpha", "description": "first"}
entity2 = {"name": "beta", "description": "second"}
invalid_entity = {"name": "bad;name", "description": "x"}


class MyModelTest(ApiTest, TestCase):
    endpoint = "/api/my-models/"
    expected_string = entity1["name"]
    data = [SetupProject(targets_and_tasks=0)]
    cases = [
        # Unauthenticated list → 401 (handled by test_anonymous_access)
        # Authenticated list → 200 for all roles (even non-members for global entities)
        ApiTestCase([Role.ADMIN, Role.AUDITOR, Role.READER]),
        # Role-based create permissions
        PostApiTestCase([Role.READER], 403, entity1),
        PostApiTestCase(["admin1", "auditor1"], 400, invalid_entity),
        PostApiTestCase(["admin1"], data=entity1, expected={"id": 1, **entity1}),
        # List after create shows the entity
        ApiTestCase(["members"], expected=[{"id": 1, **entity1}]),
        # Non-members cannot see project-scoped entities
        ApiTestCase(["not_members"]),
        # Detail access
        ApiTestCase(["admin1"], expected={"id": 1, **entity1}, endpoint="1"),
        ApiTestCase(["not_members"], 404, endpoint="1"),
        # Update
        PutApiTestCase(["not_members"], 404, entity2, endpoint="1"),
        PutApiTestCase([Role.READER], 403, entity2, endpoint="1"),
        PutApiTestCase(["admin1"], data=entity2, expected={"id": 1, **entity2}, endpoint="1"),
        # Delete
        DeleteApiTestCase(["not_members"], 404, endpoint="1"),
        DeleteApiTestCase([Role.READER], 403, endpoint="1"),
        DeleteApiTestCase(["admin1"], endpoint="1"),
        ApiTestCase([Role.ADMIN, Role.AUDITOR, Role.READER], 404, endpoint="1"),
    ]

    @cached_property
    def object(self) -> MyModel:
        return MyModel(**{**entity1, "project": self.project})
```

### ViewSet without project scope (e.g., Wordlist, User)

Use `ApiTestNoData`. No `data` attribute, no "members"/"not_members" executor strings.

```python
class WordlistTest(ApiTestNoData, TestCase):
    endpoint = "/api/wordlists/"
    expected_string = "First Wordlist"
    cases = [
        ApiTestCase([Role.READER], 403),
        ApiTestCase([Role.ADMIN, Role.AUDITOR], expected={...}, endpoint="1"),
        PostApiTestCase([Role.ADMIN, Role.AUDITOR], 400, invalid_data, format="multipart"),
        PostApiTestCase(["admin1"], data={...}, expected={...}, format="multipart"),
        ...
    ]
```

### Custom ViewSet action (e.g., /fix/, /repeat/, /members/)

Model a custom action as a `PostApiTestCase` (or `DeleteApiTestCase`) with the action path as `endpoint`:

```python
# POST /api/findings/1/fix/
PostApiTestCase(["not_members"], 404, endpoint="1/fix/"),
PostApiTestCase([Role.READER], 403, endpoint="1/fix/"),
PostApiTestCase(["auditor1"], 204, endpoint="1/fix/"),
PostApiTestCase(["admin1"], 400, endpoint="1/fix/"),  # already fixed → 400

# DELETE /api/findings/1/fix/ to un-fix
DeleteApiTestCase(["auditor1"], 400, endpoint="1/fix/"),  # not fixed → 400
DeleteApiTestCase(["admin1"], endpoint="1/fix/"),
```

### Query parameter filtering

Use `endpoint="{endpoint}?param=value"` to test filters:

```python
ApiTestCase(["members"], expected=[{"id": 1}], endpoint="{endpoint}?project=1"),
ApiTestCase(["not_members"], endpoint="{endpoint}?project=1"),
ApiTestCase(["members"], expected=[{"id": 2}], endpoint="{endpoint}?target=2"),
```

### Stats endpoint test

Stats tests require precisely crafted `SetupProject` data so the expected aggregation is deterministic:

```python
class VulnerabilityStatsTest(ApiTest, TestCase):
    endpoint = "/api/stats/vulnerabilities/"
    data = [
        SetupProject(
            vulnerabilities_fields=[
                {"severity": Severity.CRITICAL},
                {"severity": Severity.HIGH},
                {"severity": Severity.MEDIUM, "is_fixed": True},
            ]
        ),
        SetupProject(
            vulnerabilities_fields=[{"severity": Severity.LOW}]
        ),
    ]
    cases = [
        ApiTestCase(
            ["members"],
            expected=[
                {"severity": Severity.CRITICAL.value, "count": 1},
                {"severity": Severity.HIGH.value, "count": 1},
            ],
        ),
        ApiTestCase(["not_members"]),
        ApiTestCase(
            ["members"],
            expected=[{"severity": Severity.CRITICAL.value, "count": 1}],
            endpoint="{endpoint}?project=1",
        ),
        ApiTestCase(["not_members"], endpoint="{endpoint}?project=1"),
    ]
```

### Parser test

```python
from django.test import TestCase

from findings.models import Host, Port, Vulnerability
from tests.framework import ParserTest
from tests.framework.cases import ParserTestCase


class MyToolTest(ParserTest, TestCase):
    tool_name = "MyTool"   # must match Tool.name in the database
    cases = [
        ParserTestCase(
            "default.json",   # filename in tests/data/reports/mytool/
            expected=[
                {"model": Host, "ip": "10.10.10.10"},
                {"model": Port, "port": 80, "service": "http"},
                {"model": Vulnerability, "name": "CVE-2021-1234", "cve": "CVE-2021-1234"},
            ],
        ),
        ParserTestCase("empty.json", expected=[]),  # edge case: no findings
    ]
```

Put report fixture files in `tests/data/reports/<tool_name_lowercase>/`.

## Step 5 — Custom `test_*` methods

Beyond the declarative `cases` list, add imperative test methods for:
- `__str__` edge cases (`test_string` is auto-generated from `expected_string` + `object`)
- Business-logic state machines (e.g., execution status propagation)
- Integration-level behaviour that can't be expressed as a single request

```python
def test_status_propagation(self) -> None:
    execution = Execution.objects.get(pk=1)
    for status, expected_task_status in [
        (Status.RUNNING, Status.RUNNING),
        (Status.COMPLETED, Status.COMPLETED),
    ]:
        execution.status = status
        execution.save(update_fields=["status"])
        ApiTestCase(["members"], expected={"id": 1, "status": expected_task_status.value}, endpoint="1").test_case(
            0, self, self.endpoint
        )
```

You can also override `test_cases()` to set up extra state mid-sequence:

```python
def test_cases(self):
    Execution.objects.filter(id=3).update(status=Status.COMPLETED)
    super().test_cases()
```

## Step 6 — Run and verify

```bash
cd /webdev/rekono/backend
uv run manage.py test tests.<module_path> --verbosity=2
# Examples:
uv run manage.py test tests.test_targets --verbosity=2
uv run manage.py test tests.stats.test_hosts --verbosity=2
uv run manage.py test tests.parsers.test_nmap --verbosity=2
```

Fix failures before reporting done — a test that passes for the wrong reason (wrong status code ignored, wrong expected value) is worse than no test.

## File placement

| What | Where |
|------|-------|
| ViewSet / endpoint tests | `backend/tests/test_<app>.py` |
| Stats endpoint tests | `backend/tests/stats/test_<entity>.py` |
| Parser tests | `backend/tests/parsers/test_<tool>.py` |
| Report fixture files | `backend/tests/data/reports/<tool_name>/` |

## Common pitfalls

- **ID ordering** — IDs are assigned in creation order. The first `SetupProject` creates project #1, target #1, host #10 (the formula is `10 * project_number + target_index`). Get the ordering right in `expected` lists.
- **Membership** — `admin1`, `auditor1`, `reader1` are members; `admin2`, `auditor2`, `reader2` are not. Non-members get 404 on project-scoped resources, not 403.
- **Status defaults** — `PostApiTestCase` defaults to 201, `DeleteApiTestCase` to 204. Override only when the action deviates.
- **String `__str__`** — `test_string()` only runs if both `expected_string` and `object` are set. Use a `@cached_property` for `object` so it's created inside the test transaction.
- **Fixtures** — Tools, wordlists, processes, and settings are auto-loaded from Django fixtures via `BaseApp`. `Configuration.objects.get(pk=1)` is always "Nmap - TCP ports". Don't re-create them.
- **`# pytype: disable=wrong-arg-types`** — add this comment to every test file; pytype struggles with the dataclass pattern.

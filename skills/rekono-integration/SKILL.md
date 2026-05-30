---
name: rekono-integration
description: >
  Create or manage integrations with external platforms in Rekono. Use this skill whenever
  the user asks to add a new integration, CVE provider, notification channel, or external
  platform to Rekono — including tasks like "add a new integration", "add support for X",
  "integrate with Y platform", "create a CVE provider", "add a notification channel", or
  anything that involves connecting Rekono to an external service. Also use when modifying
  or troubleshooting an existing integration.
---

# Rekono Integration Skill

Rekono connects to external platforms through a layered integration system. Every integration
follows the same patterns — learn them once and you can build any new integration confidently.

## Integration Taxonomy

There are three types of integrations based on the base class they inherit from
(`backend/framework/platforms.py`):

| Type | Base Class | Purpose | Has Integration Fixture? |
|------|-----------|---------|--------------------------|
| **General integration** | `BaseIntegration` | Enrich findings or sync to external tools (DefectDojo, HackTricks, VirusTotal) | Yes |
| **CVE provider** | `BaseCveProvider` (→ `BaseIntegration`) | Enrich `Vulnerability` findings with CVE data (NvdNist, GHSA, EUVD, OSV) | Yes |
| **Notification** | `BaseNotification` | Send notifications via messaging channels (SMTP, Telegram) | No |

Key rule: **all non-notification integrations** must have an entry in
`backend/integrations/fixtures/1_integrations.json`.

---

## Checklist: Adding a New Integration

Work through each item in order. The sections below explain each step in depth.

- [ ] Pick the right base class
- [ ] Decide the structure: single file or package
- [ ] Write the integration class in `backend/platforms/`
- [ ] If settings/credentials needed: add models, serializer, view, urls, apps, admin
- [ ] Register the app in `rekono/settings.py` `INSTALLED_APPS`
- [ ] Add URL include in `rekono/urls.py`
- [ ] Add migration if models added: `uv run manage.py makemigrations`
- [ ] If settings model added: register model permissions in `security/authorization/roles.py`
- [ ] Add the integration fixture entry in `backend/integrations/fixtures/1_integrations.json`
- [ ] Update `backend/tests/test_integrations.py` to include the new integration
- [ ] Wire the integration into the right queue(s) in `backend/findings/queues.py`
- [ ] Update the nginx CSP header in `docker/nginx/nginx.conf` for the icon domain
- [ ] Add frontend settings form to `frontend/app/components/admin/integrations.vue`
- [ ] Update `frontend/app/store/integrations.ts` if store-level access is needed
- [ ] Write backend tests in `backend/tests/platforms/`
- [ ] Add docstrings and comments to all new backend files

---

## Step 1: Choose the Right Base Class

**`BaseIntegration`** — Use for anything that isn't purely CVE enrichment or notifications:
- Processes findings via `_process_finding(execution, finding)` (per-finding) or `process_findings(execution, findings)` (per-execution batch)
- Filter which finding types you care about via `finding_types = [Host, Port, ...]` (empty = all)
- Reads `enabled` from the `Integration` fixture via `self.integration.enabled`

**`BaseCveProvider`** — Use when you're querying a CVE database to enrich `Vulnerability` findings:
- Implement `_get_cve(cve: str) -> dict` and `_parse_cve(cve, data) -> CveEnrichment | None`
- The `CveEnrichment` dataclass captures: name, description, cwe, cvss_base_score, cvss_vector, cvss_version, technologies, remediation, reference, status, epss_score, epss_percentile
- Override `cve_quality_score(data)` if your provider has specific quality signals (return 0 to skip)
- `is_available()` tests with `_get_cve("CVE-2021-44228")` by default — override if needed
- `finding_types = [Vulnerability]` is already set by the base class

**`BaseNotification`** — Use for messaging channels (email, chat):
- Set `enable_field = "email_notifications"` (or whatever field on the User model controls opt-in)
- Implement `_notify_execution(users, execution, findings)` for execution notifications
- Implement `_notify_alert(users, alert, finding)` for alert notifications
- Add extra methods for non-finding notifications (invitations, password resets, etc.) and call `_notify_if_available()`
- No `Integration` fixture entry — notification availability is based on settings only

---

## Step 2: File Structure

### Simple integration (no credentials / no settings model)
Place a single file at `backend/platforms/<name>.py`.

Good examples: `backend/platforms/euvd.py`, `backend/platforms/ghsa.py`, `backend/platforms/osv.py`

```python
# backend/platforms/newprovider.py
from typing import Any
from framework.platforms import BaseCveProvider  # or BaseIntegration

class NewProvider(BaseCveProvider):
    url = "https://api.newprovider.com/v1/{cve}"
    reference = "https://newprovider.com/vuln/{cve}"

    def _get_cve(self, cve: str) -> dict[str, Any]:
        return self._request(self.session.get, self.url.format(cve=cve))

    def _parse_cve(self, cve: str, data) -> BaseCveProvider.CveEnrichment | None:
        if not data:
            return None
        return self.CveEnrichment(
            name=data.get("id"),
            description=data.get("description"),
            # ... fill other fields
        )
```

### Complex integration (with settings / credentials)
Create a package at `backend/platforms/<name>/` with these files:
- `__init__.py` (empty)
- `integrations.py` — the integration class
- `models.py` — settings model(s)
- `serializers.py` — DRF serializer(s)
- `views.py` — DRF viewset(s)
- `urls.py` — router registration
- `apps.py` — Django AppConfig
- `admin.py` — admin registration

Good examples to reference: `backend/platforms/nvdnist/`, `backend/platforms/cvecrowd/`, `backend/platforms/defectdojo/`

---

## Step 3: Settings Model (if needed)

For integrations that need credentials, create a model extending `BaseEncrypted`:

```python
# backend/platforms/myplatform/models.py
from django.db import models
from framework.models import BaseEncrypted
from security.validators.input_validator import Regex, Validator

class MyPlatformSettings(BaseEncrypted):
    _api_token = models.TextField(
        max_length=50,
        validators=[Validator(Regex.SECRET, code="api_token")],
        null=True, blank=True,
        db_column="api_token",
    )
    _encrypted_field = "_api_token"

    def __str__(self) -> str:
        return "My Platform"
```

Key rules for settings models:
- Extend `BaseEncrypted` when storing API tokens/passwords
- The encrypted field must be named `_api_token` and use `db_column="api_token"` so the serializer can use `source="secret"` — BaseEncrypted exposes the decrypted value via a `secret` property
- Access the token in the integration class as `self.settings.secret`
- Use `Validator(Regex.SECRET)` for secrets/tokens, `Validator(Regex.TARGET)` for URLs, `Validator(Regex.NAME)` for display names

---

## Step 4: Integration Class (with settings)

When your integration needs settings, add a `settings` property:

```python
# backend/platforms/myplatform/integrations.py
from typing import Any, Callable
from framework.platforms import BaseIntegration  # or BaseCveProvider
from platforms.myplatform.models import MyPlatformSettings

class MyPlatform(BaseIntegration):
    url = "https://api.myplatform.com/"

    @property
    def settings(self) -> MyPlatformSettings:
        return MyPlatformSettings.objects.first()

    def is_available(self) -> bool:
        if not self.settings or not self.settings.secret:
            return False
        try:
            self._request(self.session.get, f"{self.url}ping", timeout=5)
            return True
        except Exception:
            return False
```

If the integration needs custom authentication headers, override `_request()`:

```python
def _request(self, method: Callable, url: str, json=True, trigger_exception=True, **kwargs):
    return super()._request(
        method, f"{self.url}{url}", json, trigger_exception,
        **{**kwargs, "headers": {"x-api-key": self.settings.secret}}
    )
```

---

## Step 5: Serializer

```python
# backend/platforms/myplatform/serializers.py
from rest_framework.serializers import ModelSerializer, SerializerMethodField
from framework.fields import ProtectedSecretField
from platforms.myplatform.integrations import MyPlatform
from platforms.myplatform.models import MyPlatformSettings

class MyPlatformSettingsSerializer(ModelSerializer):
    api_token = ProtectedSecretField(required=False, allow_null=True, source="secret")
    is_available = SerializerMethodField(read_only=True)
    client = MyPlatform()

    class Meta:
        model = MyPlatformSettings
        fields = ("id", "api_token", "is_available")

    def get_is_available(self, instance) -> bool:
        return self.client.is_available()
```

Rules:
- Always use `ProtectedSecretField(source="secret")` for the token field — it masks the value in responses
- Always expose `is_available` as a `SerializerMethodField`
- The `client = MyPlatform()` instantiated at class level is intentional (cached)

---

## Step 6: View

```python
# backend/platforms/myplatform/views.py
from rest_framework.permissions import IsAuthenticated
from framework.views import BaseViewSet
from platforms.myplatform.models import MyPlatformSettings
from platforms.myplatform.serializers import MyPlatformSettingsSerializer
from security.authorization.permissions import RekonoModelPermission

class MyPlatformSettingsViewSet(BaseViewSet):
    queryset = MyPlatformSettings.objects.all()
    serializer_class = MyPlatformSettingsSerializer
    permission_classes = [IsAuthenticated, RekonoModelPermission]
    http_method_names = ["get", "put"]
```

Always `["get", "put"]` for settings — no create/delete needed.

---

## Step 7: URLs, Apps, Admin

```python
# backend/platforms/myplatform/urls.py
from rest_framework.routers import SimpleRouter
from platforms.myplatform.views import MyPlatformSettingsViewSet

router = SimpleRouter()
router.register("myplatform", MyPlatformSettingsViewSet)
urlpatterns = router.urls
```

The router prefix (`"myplatform"`) becomes the API URL segment: `/api/myplatform/`.

```python
# backend/platforms/myplatform/apps.py
from typing import Any
from django.apps import AppConfig
from framework.apps import BaseApp

class MyplatformConfig(BaseApp, AppConfig):
    name = "platforms.myplatform"
    skip_fixtures_if_model_exists = True

    def _get_models(self) -> list[Any]:
        from platforms.myplatform.models import MyPlatformSettings
        return [MyPlatformSettings]
```

```python
# backend/platforms/myplatform/admin.py
from django.contrib import admin
from platforms.myplatform.models import MyPlatformSettings
admin.site.register(MyPlatformSettings)
```

---

## Step 8: Register in Django

In `backend/rekono/settings.py`, add to `INSTALLED_APPS`:
```python
"platforms.myplatform",
```

In `backend/rekono/urls.py`, add alongside the other platform includes:
```python
path("api/", include("platforms.myplatform.urls")),
```

Then generate the migration:
```bash
uv run manage.py makemigrations
```

### Register model permissions (settings models only)

If you added a settings model, you must also register it in the `ROLES` dict in
`backend/security/authorization/roles.py`. This is how Rekono wires Django's
auto-generated model permissions (`view_`, `change_`, …) to role groups.

The `RekonoModelPermission` class (used on every settings viewset) extends
`DjangoModelPermissions` and requires `view_<model>` for GET requests and
`change_<model>` for PUT requests. Django creates those permissions automatically,
but they are only *assigned* to role groups if the model name appears in `ROLES`.
Without this entry, all requests — including Admin GET — will get 403.

Add the lowercase model name alongside the other settings entries:

```python
# backend/security/authorization/roles.py
"myplatformsettings": {"view": [Role.ADMIN], "add": [], "change": [Role.ADMIN], "delete": []},
```

The key must be the lowercase model class name (e.g. `MyPlatformSettings` → `"myplatformsettings"`).
All existing platform settings models follow the same pattern: only `ADMIN` can view or change,
no add or delete. Check the bottom of `roles.py` for the full list of examples.

---

## Step 9: Integration Fixture Entry

Every non-notification integration **must** have an entry in
`backend/integrations/fixtures/1_integrations.json`:

```json
{
    "model": "integrations.integration",
    "pk": <next_available_pk>,
    "fields": {
        "key": "myplatform",
        "name": "My Platform",
        "description": "What Rekono uses this platform for (shown in the admin UI)",
        "enabled": true,
        "reference": "https://myplatform.com/",
        "icon": "https://myplatform.com/favicon.ico"
    }
}
```

Critical: `"key"` must exactly match `MyPlatform.__name__.lower()` — the `BaseIntegration.integration`
cached property does `Integration.objects.get(key=self.__class__.__name__.lower())`. A mismatch
causes every `is_enabled()` check to fail silently.

### Update `backend/tests/test_integrations.py`

Every time a new fixture entry is added, `IntegrationTest` in `backend/tests/test_integrations.py`
**must** be updated or the test will fail with a count mismatch.

The test lists all integrations and checks the full count. The default ordering is `-id` (descending),
so the new entry (highest PK) appears **first** in the expected list. Update both `ApiTestCase`
blocks (before and after the PUT) to include the new entry:

```python
ApiTestCase(
    [Role.ADMIN, Role.AUDITOR, Role.READER],
    expected=[
        {"id": <new_pk>, "enabled": <value_from_fixture>},  # ← new entry, highest id first
        {"id": 10, "enabled": False},
        # ... rest of existing entries in descending id order ...
    ],
),
```

The `enabled` value for the new entry must match what you set in the fixture. Use the fixture file as
the source of truth — read it to get the correct `enabled` state for every integration.

---

## Step 10: Wire into Queues

### `backend/findings/queues.py` — `FindingsQueue.consume()`

Add your integration class import at the top, then add it to the appropriate list:

```python
# CVE providers — run for each Vulnerability finding, best result wins
cve_providers: list[BaseCveProvider] = [NvdNist(), GHSA(), EUVD(), OSV(), MyProvider()]

# Per-finding integrations — run for each finding matching finding_types
integrations_per_finding: list[BaseIntegration] = [HackTricks(), CveCrowd(), HostsMetadata(), VirusTotal()]

# Per-execution batch integrations — run once after all findings are processed
integrations_per_execution: list[BaseIntegration] = [DefectDojo()]

# Notification channels
notifications: list[BaseNotification] = [SMTP(), Telegram()]
```

### Monitor queue (for integrations that need periodic background polling)
If your integration has a `monitor()` method (like CVECrowd), check how it's called from the
monitor queue and wire it in the same way.

---

## Step 11: Nginx CSP Header

The integration icon URL in the fixture will be rendered as an `<img>` via `<UAvatar>` in the
frontend. The `img-src` directive in `docker/nginx/nginx.conf` must allow the icon's origin.

Find this line:
```
add_header Content-Security-Policy-Report-Only "... img-src 'self' data: www.kali.org raw.githubusercontent.com ...";
```

Add the new domain to `img-src`. For example, for `https://myplatform.com/favicon.ico`:
```
img-src 'self' data: www.kali.org raw.githubusercontent.com myplatform.com ...;
```

Use only the hostname (no path, no scheme).

---

## Step 12: Frontend Settings Form

In `frontend/app/components/admin/integrations.vue`, add a new key to `integrationsSettings`
using the integration's PK (from the fixture):

```typescript
// Add to integrationsSettings ref
<pk>: {
  config: {
    entityName: "MyPlatform",  // used to build the API URL: /api/myplatform/
    editFormFields: [
      {
        key: "api_token",
        label: "API Key",
        type: "password",
        placeholder: "Enter your MyPlatform API key",
        required: false,
      },
      // Add more fields matching the serializer
    ],
    editFormSchema: z.object({
      api_token: validation.secret("api_token", false, 50).or(z.literal("")),
    }),
  },
  // Only needed if the API URL doesn't follow the default pattern:
  // api: useApi("/api/custom-path/"),
},
```

The `fetch()` function in the component auto-builds the API URL from `entityName`:
`/api/${entityName.toLowerCase().replace(" ", "")}/` → `/api/myplatform/`

If your endpoint differs, provide an explicit `api: useApi("/api/myplatform/")`.

### Field type options
- `"text"` — plain text input
- `"password"` — masked input
- `"number"` — numeric input (use `min:`, `max:`)
- `"checkbox"` — boolean toggle
- `"select"` — dropdown (add `options: [{value, label}]`)

### Integrations without settings
If the integration has no configurable settings (like HackTricks or GHSA/EUVD/OSV), do NOT add
an entry to `integrationsSettings`. The integration card will still appear in the admin grid from
the fixture, just without a settings modal.

---

## Step 13: Integrations Store

If other components (outside the admin page) need to read this integration's enabled/available
state at runtime, update `frontend/app/store/integrations.ts`. Look at how `fetchHackTricks` or
`fetchVirusTotal` are implemented and follow the same pattern:

```typescript
// In state()
myplatform: null as Integration | null,

// In actions
fetchMyPlatform() {
  useApi("/api/integrations/")
    .get("<pk>/")
    .then((response: Integration) => (this.myplatform = response));
},

// Call it in fetch()
fetch() {
  // ...existing...
  this.fetchMyPlatform();
},
```

Only add this if you actually need to read the integration state from other components.

---

## Step 14: Write Tests

Invoke the `rekono-unit-test` skill to write backend tests for all new files.
Give it the following context:

- The new integration class name and import path
- The settings model name and endpoint (e.g. `/api/myplatform/1/`) if a settings model exists
- The mock response format your `_get_cve` / `_request` returns, so it can write realistic fixtures
- Any behaviour specific to this integration (e.g. required token check, fallback logic)

The skill will produce both the integration logic test (mocking `_request`) and the
settings API test (role-based permission cases + PUT validation) where applicable.

---

## Step 15: Add Docstrings

Invoke the `rekono-docstring` skill to add docstrings and inline comments to all
new backend files created during this integration. Pass the list of new files as
context (typically everything under `backend/platforms/<name>/`).

---

## Reference: Key Files

| File | Purpose |
|------|---------|
| `backend/framework/platforms.py` | Base classes |
| `backend/integrations/fixtures/1_integrations.json` | Integration metadata registry |
| `backend/findings/queues.py` | Where integrations are wired into processing |
| `backend/rekono/settings.py` | `INSTALLED_APPS` |
| `backend/rekono/urls.py` | URL routing |
| `docker/nginx/nginx.conf` | CSP `img-src` for icon domains |
| `frontend/app/components/admin/integrations.vue` | Settings modal configuration |
| `frontend/app/components/admin/notifications.vue` | Notification settings (reference for notification integrations) |
| `frontend/app/store/integrations.ts` | Cross-component integration state |

## Reference: Existing Integrations

| Integration | Class | Base | Has Settings | Usage |
|-------------|-------|------|--------------|-------|
| DefectDojo | `DefectDojo` | `BaseIntegration` | Yes (complex) | Per-execution batch |
| NVD NIST | `NvdNist` | `BaseCveProvider` | Yes (API token) | CVE enrichment |
| GitHub Security Advisories | `GHSA` | `BaseCveProvider` | No | CVE enrichment |
| EU Vulnerability DB | `EUVD` | `BaseCveProvider` | No | CVE enrichment |
| OSV | `OSV` | `BaseCveProvider` | No | CVE enrichment |
| HackTricks | `HackTricks` | `BaseIntegration` | No | Per-finding (Host, Port, Technology) |
| CVE Crowd | `CveCrowd` | `BaseIntegration` | Yes (+ cache model) | Per-finding + monitor |
| VirusTotal | `VirusTotal` | `BaseIntegration` | Yes (API key) | Per-finding (Host) |
| SMTP | `SMTP` | `BaseNotification` | Yes | Notifications only |
| Telegram | `Telegram` | `BaseNotification` | Yes | Notifications only |
| VulnCheck NVD++ | `VulnCheck` | `NvdNist` (→ `BaseCveProvider`) | Yes (Bearer token, required) | CVE enrichment |

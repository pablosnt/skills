---
name: rekono-docstrings
description: >
  Add or update docstrings and inline comments in Rekono backend Python files to keep
  documentation consistent with the established codebase style. Use this skill whenever
  the user asks to "add docstrings", "document backend files", "update comments",
  "improve code documentation", "add missing docstrings", or any similar request
  targeting Python files in the Rekono backend. Also invoke it at the end of any
  task that creates or modifies backend files — documentation should always be
  updated alongside code changes.
---

# Rekono Docstring Skill

This skill adds or updates Python docstrings and inline comments in Rekono backend
files so that every file's documentation is consistent with the established style
across the codebase. The goal is to make the documentation feel like it was written
by the same person, at the same level of detail, throughout.

## Step 1: Calibrate the style by reading references

Before touching any target file, read these reference files to anchor your
understanding of the established tone and structure. You don't need to read them
all — pick the ones most relevant to the file types you're about to document:

| Reference file | What it demonstrates |
|---|---|
| `backend/platforms/nvdnist/integrations.py` | Integration class: `Processing Features:`, method `Args:`/`Returns:`, non-obvious behaviour explained in docstrings |
| `backend/platforms/nvdnist/models.py` | Settings model: `Attributes:` + `Example:` block, `__str__` docstring |
| `backend/platforms/nvdnist/serializers.py` | Serializer: `Attributes:`, inner `Meta` class docstring, computed field docs |
| `backend/platforms/nvdnist/apps.py` | AppConfig: class + `_get_models` method |
| `backend/framework/platforms.py` | Base classes: `Security Features:`, complex method signatures |
| `backend/security/authorization/permissions.py` | Inline `#` comments explaining *why*, not *what* |

## Step 2: Identify the target files

The target files come from context (e.g. "the new VulnCheck package") or from an
explicit list. For each file, you will add or update:

- The **module-level docstring** (top of file, before any imports)
- **Class docstrings** (every class, including inner classes like `Meta`)
- **Method docstrings** (every method, including `__str__`, `__repr__`, properties)
- **Inline `#` comments** where non-obvious logic needs explanation

## Step 3: Apply docstrings following the established patterns

### Module docstrings

Every `.py` file needs one. Structure: a short noun-phrase title, then 2–3 sentences
expanding on what the module contains and why it exists.

```python
"""Django models for MyPlatform configuration and settings.

Provides the MyPlatformSettings model for managing API credentials required
to authenticate with the MyPlatform service. Supports encrypted storage of
sensitive tokens with automatic encryption/decryption via BaseEncrypted.
"""
```

For `__init__.py` packages: describe the package as a whole and list its key
capabilities — don't just repeat the main class docstring.

### Class docstrings

All classes follow the same skeleton:
1. One-line summary (imperative or present-tense noun phrase)
2. Blank line + multi-sentence description (2–4 sentences)
3. Optional sections in this order: `Processing Features:`, `Security Features:`,
   `Use Cases:`, `Role Hierarchy:`, `Attributes:`, `Example:`

**Integration class** — use `Processing Features:` to list what the integration does,
and `Attributes:` for class-level constants like `url`:
```python
class MyPlatform(BaseCveProvider):
    """Integration class for MyPlatform vulnerability intelligence.

    Extends BaseCveProvider to query MyPlatform's CVE index using Bearer
    token authentication. Reuses NvdNist parsing logic since the response
    schema mirrors the NVD format exactly.

    Processing Features:
        - CVE data retrieval via MyPlatform API with Bearer token authentication
        - CVSS and CWE extraction via inherited NVD NIST parsing logic
        - Availability gated on required token presence

    Attributes:
        url (str): MyPlatform API endpoint URL
    """
```

**Settings model** — `Attributes:` for each field + an `Example:` showing typical usage:
```python
class MyPlatformSettings(BaseEncrypted):
    """Model for MyPlatform API configuration and authentication settings.

    Manages the Bearer API token required for authenticating requests to
    MyPlatform. Supports encrypted storage with automatic encryption/decryption
    through the BaseEncrypted framework.

    Attributes:
        _api_token (TextField): Encrypted Bearer token (max N chars)
        _encrypted_field (str): Field name for encryption configuration

    Example:
        Configure MyPlatform API integration:

        ```python
        settings = MyPlatformSettings.objects.first()
        settings.secret = "your-api-token"
        settings.save()
        ```
    """
```

**Serializer** — `Attributes:` listing each DRF field declared on the class. The inner
`Meta` class also needs its own short docstring:
```python
class MyPlatformSettingsSerializer(ModelSerializer):
    """Serializer for MyPlatform platform settings.

    Handles serialization and deserialization of MyPlatformSettings objects.
    Includes protected secret field handling and computed availability status.

    Attributes:
        api_token (ProtectedSecretField): Secured token field with masking
        is_available (SerializerMethodField): Computed API availability flag
        client (MyPlatform): Shared integration client for availability checks
    """

    class Meta:
        """Meta configuration for MyPlatformSettingsSerializer.

        Attributes:
            model (Model): The MyPlatformSettings model to serialize
            fields (tuple): Field names to include in serialization
        """
```

**ViewSet** — `Attributes:` for the four standard attributes:
```python
class MyPlatformSettingsViewSet(BaseViewSet):
    """ViewSet for managing MyPlatform platform configuration.

    Provides REST API endpoints for retrieving and updating MyPlatform
    platform settings including token management and availability status.

    Attributes:
        queryset (QuerySet): All MyPlatformSettings objects
        serializer_class (Serializer): Serializer for settings operations
        permission_classes (list): Required permissions for access
        http_method_names (list): Allowed HTTP methods (GET, PUT only)
    """
```

**AppConfig** — `Attributes:` for `name` and `skip_fixtures_if_model_exists`:
```python
class MyplatformConfig(BaseApp, AppConfig):
    """Configuration class for MyPlatform application.

    Extends BaseApp and AppConfig to provide proper Django application
    setup with model registration and fixture management.

    Attributes:
        name (str): Application name for Django registration
        skip_fixtures_if_model_exists (bool): Fixture loading optimization flag
    """
```

### Method docstrings

Every method, property, and `__str__` needs a docstring. Use Google style:

```python
def _get_cve(self, cve: str) -> dict[str, Any]:
    """Retrieve CVE information from MyPlatform API.

    Explain any non-obvious behaviour here — e.g. why the response is
    unwrapped a certain way, or what the fallback return value means.

    Args:
        cve (str): CVE identifier to retrieve information for.

    Returns:
        dict[str, Any]: Parsed CVE record matching NVD schema, or an empty
                        list if no records were returned.
    """
```

Even one-liners like `__str__` need at minimum a `Returns:` section:
```python
def __str__(self) -> str:
    """Return string representation of MyPlatform settings.

    Returns:
        str: Platform name identifier for display purposes.
    """
```

### Inline `#` comments

Add `#` comments only for non-obvious design choices — the *why*, not the *what*.
Good candidates:
- A workaround for a specific API quirk
- An ordering decision that isn't obvious from the names
- A guard condition that exists because of a subtle edge case

Bad (restates the code): `# Check if token exists`
Good (explains why): `# VulnCheck requires auth for all calls; skip the network check entirely`

Don't add comments to obvious code. Fewer, better-targeted comments are more
valuable than comprehensive narration.

## Step 4: Tone and consistency rules

- **Verbs for methods**: active present tense — "Retrieve…", "Check…", "Parse…", "Extract…"
- **Verbs for classes/modules**: passive present tense — "Provides…", "Manages…", "Handles…"
- **Precision over completeness**: document the *how* and *why* of non-obvious choices;
  don't explain what the identifier name already communicates
- **Consistency across files**: if a pattern appears in one file (e.g. how `_get_models`
  is described in one AppConfig), use the same phrasing in equivalent files

## Step 5: Verify

After editing, run the linters to confirm nothing was accidentally broken:

```bash
uvx ruff check <files>
uvx flake8 <files>
```

Fix any issues before finishing.

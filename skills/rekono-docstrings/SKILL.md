---
name: rekono-docstrings
description: >
  Add, update, or trim docstrings and inline comments in Rekono backend Python files,
  following the Google Python style guide at a level of detail proportional to the code's
  complexity. Use this skill whenever the user asks to "add docstrings", "document backend
  files", "update comments", "improve code documentation", "add missing docstrings",
  "clean up the comments", "remove excessive comments", "this file is over-documented", or
  any similar request targeting Python files in the Rekono backend — it governs removing
  documentation just as much as writing it. Also invoke it at the end of any task that
  creates or modifies backend files — documentation should always be updated alongside
  code changes.
---

# Rekono Docstring Skill

Document Rekono backend code in the [Google Python style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings),
section 3.8. Google is the authority here for *format* and for *volume* — the same
section that tells you how to shape a docstring also tells you when not to write one.

Read §3.8 directly if you need exact wording. Everything below is that section applied
to Rekono, with the two places we knowingly extend it called out as such.

## Two forces, and the gap between them

Google sets a floor and a ceiling. Calibration is finding the point between them.

**The floor (§3.8.3):** *"A docstring should give enough information to write a call to
the function without reading the function's code."* A caller must be able to learn the
calling syntax and the semantics — what goes in, what comes back, what raises, what gets
mutated as a side effect.

**The ceiling (§3.8.2.1):** *"Docstrings that do not provide any new information should
not be used."* Google writes that sentence about test modules, but it is the reasoning
behind every omission allowance in §3.8 — behind §3.8.3's "these sections can be omitted
in cases where the function's name and signature are informative enough," and behind
§3.8.3.1's exemption for overrides.

So before writing a line, ask: **can a caller use this correctly from the name, the
signature, and the annotations alone?** If yes, one line is the finished docstring. If
no, write precisely the part that's missing.

Noise is not neutral. A docstring that restates the signature pushes the actual code
further apart on screen, and it trains readers to skim past docstrings — so the one
docstring that *does* carry a hard-won insight gets skipped too. Over-documenting is how
documentation stops working.

## Docstring format (§3.8.1)

- Always the three-double-quote `"""` form.
- The summary line is **one physical line of at most 80 characters**, terminated by a
  period, question mark, or exclamation point. This cap holds even though Rekono's code
  line limit is 120 — 80 applies to the summary line specifically.
- Writing more is *encouraged* when there is more to say. When you do: a blank line after
  the summary, then the body starting at the same column as the opening `"""`.
- Section bodies use a hanging indent of 2 or 4 spaces. Pick one and keep it consistent
  within the file.

## Where a docstring is required

| Construct | Rule |
|---|---|
| Module | Always (§3.8.2) — describes the contents and usage of the module |
| Class | Always (§3.8.4) outside `tests/` — including nested `Meta`, `AppConfig`, and exception classes |
| Function / method / generator / property | When it is part of the public API, of nontrivial size, or has non-obvious logic (§3.8.3) |
| Anything under `tests/` | **Never** — out of scope entirely, see below |

Almost every Rekono function meets at least one of those, so write one. But a *one-line*
docstring is a complete docstring — the named sections are what's optional.

### Tests

**Tests are out of scope for this skill. Leave them exactly as they are.**

This is not a rule about *how* to document tests — it is a rule that this skill does not
touch them at all. When a task sweeps up files under `tests/`, or a test file sits in a
directory you're documenting, skip it:

- Don't add a module, class, or method docstring.
- Don't add comments.
- **Don't remove comments either**, however excessive they look.

That last point is the one to internalise, because the rest of this skill trains you to
delete. Test comments are exempt from that instinct. A test is often harder to read than
the code it covers — the setup is implicit, the assertions are dense, and a throwaway
one-line comment marking which scenario a block is exercising saves real time. Their
authors put them there deliberately. Deleting them is a loss even when they'd be
over-commenting anywhere else.

Google supports the docstring half of this: a test method is not public API, is not of
nontrivial size, and has no non-obvious logic, so it fails all three of §3.8.3's criteria,
and §3.8.2.1 makes the test module docstring optional outright with a blunt example of
what not to write:

```python
"""Tests for foo.bar."""
```

Test *classes* are a deliberate deviation: §3.8.4 asks every class for a docstring and
grants no exemption for tests. Rekono skips it anyway, because 155 docstrings restating
their own class names is exactly the noise that stops people reading docstrings at all.

```python
class ToolTest(ApiTestNoData, TestCase):
    endpoint = "/api/tools/"
    expected_string = nmap
    cases = [
        ApiTestCase([Role.READER], 403),
    ]
```

The only thing that overrides this is the user asking directly — "document this test",
"explain what this fixture does". Then do it, and calibrate as you would anywhere else.

**Overrides (§3.8.3.1):** Google waives the docstring only for a method explicitly
decorated with `@override`. Rekono targets Python 3.11 and does not depend on
`typing_extensions`, so `@override` is not in use here — undecorated overrides
(`has_permission`, `get_queryset`, `__str__`) still take a docstring. One line when they
follow the base contract; a real explanation when they materially refine it or add a
side effect.

## Deciding how much to write

These tiers describe **functions, methods, and properties** — the constructs whose
sections Google lets you omit (§3.8.3). Classes are not on this scale: outside `tests/`
they always follow §3.8.4, meaning a summary line plus an `Attributes:` section covering
their public attributes. See the class section below.

Match depth to what the reader is missing. Most functions in a typical Rekono file land
in tier 1 or 2; tier 3 is for the handful of places where the code is genuinely hard.

### Tier 1 — one line, no sections

The name, signature, and annotations already tell the whole story. Google permits
omitting the named sections exactly here: when they are "informative enough that it can
be aptly described using a one-line docstring."

Applies to `__str__`, one-line delegates, simple property getters, `_get_models` in an
`AppConfig`, and overrides that don't change the base contract.

```python
def __str__(self) -> str:
    """Return the platform name identifier."""
    return "NVD NIST"

@property
def settings(self) -> NvdNistSettings:
    """The NVD NIST configuration, or None if it has not been created yet."""
    return NvdNistSettings.objects.first()
```

No `Args:`. No `Returns:`. Adding either here would restate the signature.

### Tier 2 — summary plus what the signature can't say

The default for real public methods. A one-line summary, then *only* the section that
carries information a caller doesn't already have.

```python
def _get_cve(self, cve: str) -> dict[str, Any]:
    """Retrieve CVE information from the NVD API.

    Returns:
        The CVE record, or an empty list when NVD reports no matching
        vulnerability.
    """
```

`Returns:` earns its place because "an empty list from a `dict` return type" is a real
surprise — the annotation doesn't capture it. There is no `Args:` because `cve: str` on
a method named `_get_cve` is already fully explained.

### Tier 3 — the hard cases, split between docstring and comments

For code whose *why* or *how* a reader cannot reconstruct: non-obvious algorithms,
priority or ordering walks, workarounds for external API quirks, security-sensitive
decisions, anything where being wrong has consequences.

**This is where long documentation is correct and welcome.** If a developer coming back
in six months would otherwise have to reverse-engineer the logic, spend the paragraph.
Not over-documenting the simple code is exactly what buys you room here.

But Google is specific about *where* that paragraph goes (§3.8.3). The docstring
"should describe the function's calling syntax and its semantics, but generally not its
implementation details, unless those details are relevant to how the function is to be
used… details of a function's implementation that are not relevant to the caller are
better expressed as comments alongside the code than within the function's docstring."

So split it:

- **Caller-visible semantics → docstring.** What the result means, which inputs are
  rejected, what gets mutated, what raises.
- **Mechanism → block comments in the body.** Why this ordering, why this workaround,
  what the external API does that forced this shape.

```python
def cve_quality_score(self, data: BaseCveProvider.CveEnrichment) -> int:
    """Calculate the NVD-specific data quality score.

    Args:
        data: Enrichment data whose NVD analysis status drives the score.

    Returns:
        Quality score adjusted for NVD analysis status. Zero for CVEs whose NVD
        analysis has not completed or that were rejected, since their data is
        not reliable yet.
    """
    if data.status in UNRELIABLE_STATUSES:
        return 0
    # "Modified" means NVD is revising a CVE that already passed analysis, so the
    # data is usable but less settled than a plain accepted record. Penalise it
    # instead of zeroing it, or every routine revision would drop out of ranking.
    return base - (MODIFIED_PENALTY if data.status == "modified" else 0)
```

## The sections, and only these

Google defines exactly four:

- `Args:` (§3.8.3)
- `Returns:`, or `Yields:` for generators (§3.8.3)
- `Raises:` (§3.8.3)
- `Attributes:` for classes (§3.8.4)

Anything else is invented. Headings found elsewhere in this codebase —
`Processing Features:`, `Security Features:`, `Use Cases:`, `Role Hierarchy:`,
`Permission Mapping:`, `Example:` — are not Google style, and in practice they are bullet
lists of things the code already shows. If a point genuinely matters, make it a sentence
in the description. **Inventing a heading is a reliable signal that you are enumerating
rather than explaining.**

**No redundant types.** Google says the description should include the type "if the code
does not contain a corresponding type annotation." Rekono is annotated throughout, so it
doesn't. Write `cve: CVE identifier in CVE-YYYY-NNNN form.`, never
`cve (str): CVE identifier…`. Same in `Returns:` — describe the value, don't lead with
`dict[str, Any]:`. The signature already states the type; repeating it is the purest form
of no-new-information.

**`Args:`** — omit the whole section when the parameter names and annotations carry the
meaning. Include it when a parameter has a constraint, a unit, a format, a set of
accepted values, or a `None` behaviour that isn't visible. When you do include it, list
*every* parameter: Google says "list each parameter by name," and a half-filled section
leaves the reader wondering what happened to the rest. `*foo` and `**bar` are listed
under those names.

**`Returns:`** — not required when the function returns only `None`. May be omitted when
the summary starts with "Return", "Returns", "Yield", or "Yields" *and* that sentence
fully describes the value. Include it when the value carries meaning beyond its type: a
sentinel, an empty-versus-absent distinction, a shape the annotation doesn't capture. For
generators, `Yields:` documents what `next()` produces, not the generator object.

**`Raises:`** — list the exceptions relevant to the interface. Do *not* document
exceptions that fire because the caller violated the documented API; that would make
misuse part of the API.

**`Attributes:`** — see the class section below.

## Module docstrings (§3.8.2)

Every file starts with a docstring describing its contents and usage: a one-line summary,
a blank line, then an overall description. A brief description of exported classes and
usage examples is optional.

Keep the description to what a reader gains from — what the module is for, how its pieces
relate, or a constraint spanning the file. Two or three sentences is an upper bound, not
a target. When the summary line genuinely covers the module, a single line is a legitimate
result.

```python
"""Django models for NVD NIST platform configuration.

Stores the NVD API token, which raises the request rate limit but is optional —
the integration falls back to unauthenticated requests when it is absent.
"""
```

The second paragraph is worth writing because "the token is optional" is real
information. Without such a fact, the summary line alone is the whole docstring.

Usage examples belong here, not in class or method docstrings — Google's template
introduces them with `Typical usage example:`. Include one only when the calling
convention is genuinely non-obvious, such as an encrypted field where you assign to one
attribute and a different one is persisted. An example showing `obj.save()` teaches
nothing.

```python
"""Django models for VulnCheck platform configuration.

Typical usage example:

  settings = VulnCheckSettings.objects.first()
  settings.secret = "..."  # encrypted into _api_token on save
  settings.save()
"""
```

For `__init__.py`, describe what the package provides as a whole rather than repeating
the main class docstring.

Test modules are the exception to "every file gets one" — see [Tests](#tests) above.

## Class docstrings (§3.8.4)

Every class outside `tests/` gets one, starting with a **one-line summary of what an
instance represents**. Google names two specific failure modes:

- Don't restate that it is a class. `"""The address of a cheese shop."""`, not
  `"""Class that describes the address of a cheese shop."""`
- Exception subclasses describe what the exception *represents*, not the context in which
  it is raised. `"""No more cheese is available."""`, not
  `"""Raised when no more cheese is available."""`

Add a description paragraph when there is something the reader needs: the role the class
plays, why it extends what it extends, or a behaviour not apparent from its methods. When
there isn't, the summary line alone is the whole docstring. Two to four sentences is an
upper bound, not a quota.

```python
class NvdNist(BaseCveProvider):
    """Integration with the National Vulnerability Database.

    Enriches findings with CVSS scores, CWE classifications, and affected
    technologies. An API token is optional and only raises the rate limit.
    """
```

### `Attributes:`

Google: public attributes, **excluding properties**, are documented in an `Attributes:`
section formatted like `Args:`. Apply this literally — including Django and DRF
class-body declarations such as `model`, `fields`, `queryset`, `serializer_class`,
`permission_classes`, and `http_method_names`.

Three things fall outside it:

- **Private fields** (`_api_token`, `_encrypted_field`) are not public — skip them.
- **Properties** are excluded by rule — they carry their own docstring.
- **Nested classes** (`Meta`) are not data attributes — they get their own class
  docstring instead of an `Attributes:` entry.

Documenting a declaration is not permission to pad it. Each entry is one short line, and
the ceiling from §3.8.2.1 applies to its *content*: say what the value means for a reader,
not what it literally is.

```python
class VulnCheckSettingsViewSet(BaseViewSet):
    """Read and update the VulnCheck platform settings.

    Attributes:
        queryset: The single settings row, loaded from a fixture after migration.
        serializer_class: Keeps the API token masked on read and encrypted on write.
        http_method_names: GET and PUT only — the row is never created or deleted
          through the API.
    """
```

The same section written without thought passes the letter of §3.8.4 and fails §3.8.2.1:

```python
    Attributes:
        queryset: The queryset.
        serializer_class: The serializer class.
        http_method_names: The allowed HTTP methods.
```

If an attribute really has nothing surprising about it, describe the role it plays rather
than echoing its name. That is the floor, not an invitation to expand.

Nested `Meta` classes take a one-line docstring and no `Attributes:` block of their own —
their declarations are already covered by the surrounding class's description.

```python
class Meta:
    """Serializer configuration for VulnCheck settings."""

    model = VulnCheckSettings
    fields = ("id", "api_token", "is_available")
```

### Properties (§3.8.3)

A `@property` docstring uses **attribute style, not verb style**. Google is explicit:
`"""The Bigtable path."""`, rather than `"""Returns the Bigtable path."""`. A property
reads as data, so its docstring is a noun phrase — the same shape as an `Attributes:`
entry. This is the one place the file-wide verb consistency rule does not reach.

## Block and inline comments (§3.8.5)

Google opens §3.8.5 by naming both the place and the test:

> "The final place to have comments is in **tricky parts of the code**. **If you're going
> to have to explain it at the next code review, you should comment it now.**"

That is the bar, and it is a high one. Before writing a comment, ask: **would a reviewer
stop on this line and ask why?** If the answer is no, the comment does not go in. Code
that a competent Python developer reads once and understands needs nothing — Google is
explicit that you should "assume the person reading the code knows Python (though not
what you're trying to do) better than you do," and that you should "never describe the
code."

So there are exactly two things worth a comment:

- **Something a reviewer would question.** A surprising ordering, a value that looks
  wrong until you know why, a workaround for an external API's behaviour, a deliberate
  omission.
- **Complexity the code genuinely cannot carry itself.** A non-obvious algorithm, an
  invariant spanning several statements, a security-relevant decision.

For those, comment at whatever length the explanation actually needs — §3.8.3 routes
mechanism here on purpose, and this is the material that saves someone weeks in six
months. Everything else is over-commenting, and it costs more than it gives: it pushes
the code apart and buries the two comments that mattered.

Complicated operations get a few lines of comment before they commence; non-obvious ones
get a short comment at the end of the line.

Format: an inline comment starts at least 2 spaces from the code, and `#` is followed by
at least one space.

```python
# NVD returns metrics keyed by CVSS version; walk newest to oldest so a v4 score
# wins over a v2 score for the same CVE.
for version in ["40", "4", "31", "30", "3", "2"]:
```

```python
if not self.settings.secret:
    return []  # VulnCheck rejects unauthenticated calls, so skip the request entirely
```

A comment earns its line by saying something still true about the finished code — a
constraint, a quirk, a reason for an ordering. It is never a note about the edit you just
made. When documenting code that was changed to fix a bug, describe the corrected
behaviour as if it had always been that way: the reader never saw the old version, and
the fix is not part of the code's meaning.

Bad, because it describes the code: `# Check if the token exists`
Bad, because it narrates the edit: `# Return an empty list here to avoid the crash we had before`

Don't comment obvious code — a file with three well-placed comments is more useful than
one with thirty.

## Consistency, punctuation, grammar (§3.8.1, §3.8.6)

Google allows either descriptive-style (`"""Fetches rows from a Bigtable."""`) or
imperative-style (`"""Fetch rows from a Bigtable."""`) "but the style should be consistent
within a file." Rekono is overwhelmingly **imperative** for methods ("Get…", "Return…",
"Check…", "Parse…", "Validate…"), so write methods that way and hold it for every method
in the file. Don't mix "Retrieve…" on one method with "Retrieves…" on the next.

Two forms sit outside that rule by Google's own design, so they don't break consistency:

- **Classes and modules** take a noun phrase describing what the thing is.
- **Properties** take a noun phrase describing the value (§3.8.3, above).

When equivalent members exist across files — `_get_models` in each `AppConfig`, for
example — phrase them the same way.

Comments should read as narrative text (§3.8.6): proper capitalisation and punctuation,
complete sentences where that is clearer. End-of-line comments can be less formal, but be
consistent about it within a file.

## Working on existing files

When a file already has documentation, calibrate it rather than adding to it. **Removal
is the work**, not damage to be minimised. A request to "update the comments" or "improve
the docs" is as much a mandate to delete over-documentation as to add what's missing — if
you finish with a smaller file than you started, that is a successful outcome, not a
failed one.

This applies to comments and docstrings equally. Over-commenting is the more common
failure of the two in this codebase, and it is the harder one to notice, because each
individual comment looks harmless. Judge them by the same §3.8.5 test used when writing:
**would a reviewer have stopped on this line and asked why?** If not, delete the comment.

Comments to delete on sight:

- Ones that describe the statement they sit on — `# Check if the token exists` above
  `if not self.settings.secret:`. Google's "never describe the code" is a deletion
  instruction as much as a writing one.
- Ones that narrate an edit rather than the code — `# Return an empty list here to avoid
  the crash we had before`, `# Changed this to fix the timeout`. The reader never saw the
  old version.
- Section-banner comments (`# ---- Helpers ----`, `# Main logic`) that only restate the
  structure already visible in the definitions below them.
- Ones that repeat what the docstring directly above them just said.
- Commented-out code. Delete it; that is what version control is for.

Docstrings to fix:

- Strip redundant types: `cve (str):` → `cve:`, and `Returns: dict[str, Any]: …` → a
  plain description.
- Delete invented sections (`Use Cases:`, `Security Features:`, `Example:`) and fold any
  surviving point into the description as a sentence.
- Reduce a padded `__str__` or delegate docstring to one line.
- Rewrite property docstrings from `"""Return the X."""` to `"""The X."""`.
- Rewrite empty `Attributes:` entries so each says something — don't delete the section,
  since §3.8.4 requires it, but don't leave `fields: The fields.` standing either.
Files under `tests/` are skipped entirely — no additions, and no deletions either. See
[Tests](#tests).

What to leave alone: a long docstring or a long comment that explains something hard.
Length is only a problem when it isn't carrying information. Deleting the one comment that
records why an ordering matters is a worse outcome than leaving ten harmless ones — so
when a comment states a reason, a constraint, or an external quirk, keep it even if it
runs several lines.

## Verify

After editing, confirm nothing was broken:

```bash
uvx ruff check <files>
uvx flake8 <files>
```

Then reread your own output once, asking of each block: what would a reader lose if this
were deleted? Delete what survives that question with "nothing."

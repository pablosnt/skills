---
name: rekono-page
description: Create new frontend CRUD pages for the Rekono application using CrudPage and CrudConfig patterns. Use when creating listing pages, data management interfaces, findings pages, finding detail pages, or any frontend page that needs to interact with Rekono's backend API endpoints. Also use for FindingsSingle detail pages, findings listing wrappers with FindingsMultiple, or any page under projects/[project_id]/.
---

# Rekono Page Creator

A skill for creating new frontend CRUD pages for the Rekono offensive security platform using established patterns and components.

## When to use

Use this skill when:
- Creating new frontend pages that display and manage data from the backend
- Building listing/table views for new entities
- Setting up grid/card views for data display
- Creating forms for data creation/editing/deletion
- Implementing search, filtering, and pagination functionality
- Integrating with existing Django REST API endpoints
- Building findings-type listing pages (OSINT, vulnerabilities, ports, credentials, etc.) using `FindingsMultiple`
- Building finding detail pages for a single entity (e.g. `/vulnerabilities/[id]`) using `FindingsSingle`

## Architecture Overview

Rekono uses a Vue.js/Nuxt frontend with a standardized CRUD pattern:
- **CrudPage**: Main component that orchestrates the entire listing page
- **CrudConfig**: Configuration object that defines behavior, permissions, and UI
- **FindingsMultiple**: Wrapper for findings listing pages — extends CrudPage with triage/fix modals, scanner columns, HackTricks, etc.
- **FindingsSingle**: Wrapper for individual finding detail pages — header card with status, metadata grid, exposure window
- **Backend integration**: Django REST Framework APIs with ViewSets and serializers

## Frontend-Backend Mapping

### 1. API Endpoints
- **Frontend**: `config.endpoint = "/api/tools/"`
- **Backend**: Django ViewSet with `queryset` and URL routing
- **Example**: ToolViewSet in `/backend/tools/views.py`

### 2. Permissions
- **Frontend**: `config.canRead/canCreate/canEdit/canDelete` using `userStore.is_auditor/is_admin`
- **Backend**: `permission_classes = [IsAuthenticated, RekonoModelPermission, OwnerPermission]` in ViewSet
- **User roles**: `is_auditor` (read access), `is_admin` (full access)
- **Owner permissions**: For edit/delete operations, use `userStore.is_admin || isOwner(item)` pattern

### 3. Filtering
- **Frontend**: `config.filters` array with filter configurations
- **Backend**: `filterset_class` in ViewSet (e.g., `ToolFilter`)
- **Django**: Uses django-filters with FilterSet classes

### 4. Search
- **Frontend**: `config.searchable = true`, `config.searchPlaceholder`
- **Backend**: `search_fields` in ViewSet (e.g., `["name", "command", "script"]`)

### 5. Ordering
- **Frontend**: `config.ordering` array, `config.defaultOrdering`
- **Backend**: `ordering_fields` in ViewSet (e.g., `["id", "name", "command"]`)

### 6. Form Validation
- **Frontend**: `config.formSchema` using Zod validation
- **Backend**: Django serializers with field validation and model constraints

### 7. Model Choices
- **Frontend**: Static options imported from `~/constants`, dynamic options via `useOptions()` composable
- **Backend**: Django model field choices exposed via serializers

## Instructions

### 1. Analyze the Backend

First, examine the existing backend structure:

```bash
# Find the relevant Django app
ls /webdev/rekono/backend/

# Check models, views, serializers, filters
ls /webdev/rekono/backend/[app_name]/
```

Key files to examine:
- `models.py` - Data structure and field definitions
- `views.py` - ViewSet configuration and permissions
- `serializers.py` - API data format and validation
- `filters.py` - Available filter options
- `admin.py` - Admin interface configuration (for insights)

### 2. Create the Vue Page

Create the new page in `/webdev/rekono/frontend/app/pages/[page-name].vue`:

#### Basic Structure

```vue
<template>
  <CrudPage :config="config">
    <!-- Grid view item template (if useGrid: true) -->
    <template #item="{ item }">
      <UPageCard
        :title="item.name"
        :description="item.description"
        variant="subtle"
        spotlight
      >
        <template #leading>
          <UIcon name="i-lucide-icon-name" class="text-xl text-primary" />
        </template>
        <!-- Additional card content -->
      </UPageCard>
    </template>
  </CrudPage>
</template>

<script setup lang="ts">
import type { CrudConfig } from "~/types/crud";
import { useUserStore } from "~/store/user";
import type { YourModel } from "~/types/models";
import { yourConstant } from "~/constants";

const userStore = useUserStore();

const config: CrudConfig<YourModel> = reactive({
  // ... configuration
});
</script>
```

#### Table Configuration

For table-based views, always use the `useTable()` composable for cell rendering — never write raw `h("span", ...)` cells manually:

```typescript
const table = useTable();

const config: CrudConfig<YourModel> = reactive({
  tableColumns: [
    {
      accessorKey: "id",
      header: "ID",
      icon: "i-lucide-hash",
      cell: ({ row }) => table.valueCell(row.getValue("id")),
    },
    {
      accessorKey: "name",
      header: "Name",
      icon: "i-lucide-case-sensitive",
      cell: ({ row }) => table.valueCell(row.getValue("name")),
    },
    {
      accessorKey: "status",
      header: "Status",
      icon: "i-lucide-activity",
      cell: ({ row }) => {
        const status = myStatuses.find((s) => s.value === row.getValue("status"));
        return table.badgeCell(status?.value, status?.icon, status?.color);
      },
    },
    {
      accessorKey: "owner",
      header: "Owner",
      icon: "i-lucide-user",
      cell: ({ row }) => table.usernameCell(row.getValue("owner")),
    },
    {
      accessorKey: "notes",
      header: "Notes",
      icon: "i-lucide-notebook",
      cell: ({ row }) =>
        table.counterCell(
          row.getValue("notes").length || 0,
          `/projects/${route.params.project_id}/notes?target=${row.original.id}`,
        ),
    },
    // Add more columns based on model fields
  ],
  tableColumnsVisibility: {
    id: false,   // Hide ID column by default
    owner: false,  // Hide owner if not needed
  },
});
```

#### useTable composable — available cell helpers

`useTable()` returns these ready-made cell renderers. Use them instead of manual `h()` calls:

| Method | Use case |
|--------|----------|
| `table.valueCell(value?, extraClasses?)` | Plain text cell. Shows `—` when value is falsy. |
| `table.noDataCell` | Standalone `—` cell for empty data (pre-built, not a function). |
| `table.badgeCell(value, icon?, color?, variant?)` | `UBadge` cell. Defaults to `neutral`/`subtle`. |
| `table.iconAndValueCell(value, icon, color?)` | Icon + text side by side. |
| `table.hostCell(host, project)` | OS icon + host IP/domain, links to host detail page. |
| `table.portCell(port, project)` | Port icon + port number, links to port detail page. |
| `table.technologyCell(technology, project)` | `name - version` text, links to technology page. |
| `table.toolCell(tool, configuration?)` | Tool avatar/icon + name, optionally with configuration. |
| `table.counterCell(count, link, internal?)` | `0` in muted style or a clickable count linking to a filtered page. |
| `table.linkCell(link, icon?, text?, internal?)` | Internal link with optional icon + text. |
| `table.externalLinkCell(link, icon?, text?)` | External link (opens in new tab, `text-primary` style). |
| `table.usernameCell(user)` | `@username` formatted cell. |
| `table.vulnerabilityCell(vulnerability, project)` | Vulnerability CVE or name, links to vulnerability detail page. |

### 3. Configure Core Settings

```typescript
const config: CrudConfig<YourModel> = reactive({
  // API Configuration
  endpoint: "/api/your-endpoint/",
  entityName: "Item",
  entityNamePlural: "Items",
  icon: "i-lucide-your-icon",

  // Display Mode
  useGrid: false,  // true for card view, false for table view

  // Search Configuration
  searchable: true,
  searchPlaceholder: "Search items...",

  // Pagination
  pageSize: 25,
  pageSizeOptions: [25, 50, 100],
  defaultOrdering: "-id",  // Default sort (- for descending)

  // Permissions (map to Django permissions)
  canRead: userStore.is_auditor,
  canCreate: userStore.is_auditor,
  canEdit: userStore.is_admin,
  canDelete: userStore.is_admin,
});
```

### 4. Add Filtering

Map frontend filters to Django FilterSet fields:

```typescript
filters: [
  {
    key: "status",  // Must match Django filter field
    label: "Status",
    icon: "i-lucide-activity",
    type: "select" as const,
    options: statusOptions,  // From ~/constants or useOptions()
  },
  {
    key: "created_by",
    label: "Created By",
    icon: "i-lucide-user",
    type: "select" as const,
    options: userOptions,  // Populated from API via useOptions()
  },
  {
    key: "is_active",
    label: "Active",
    type: "checkbox" as const,
  },
  {
    key: "size",
    label: "Size Range",
    icon: "i-lucide-ruler",
    type: "range" as const,
    min: 0,
    max: 1000,
    step: 10,
    multiple: true,
  },
],
```

### 5. Configure Forms

For create/edit functionality:

```typescript
// Common form fields
const formFields = [
  {
    key: "name",
    label: "Name",
    type: "text",
    required: true,
    placeholder: "Enter name",
  },
  {
    key: "description",
    label: "Description",
    type: "textarea",
    placeholder: "Enter description",
  },
  {
    key: "category",
    label: "Category",
    type: "select",
    required: true,
    options: categoryOptions,  // From ~/constants
  },
];

// Validation schema
formSchema: z.object({
  name: validation.name("name", true, 100),
  description: z.string().optional(),
  category: z.enum(categoryChoices),
}),

// Form configuration
createFormFields: formFields,
createFormSchema: formSchema,
editFormFields: formFields,
editFormSchema: formSchema,
```

### 6. Permission Patterns

**CRITICAL**: Use exact patterns from `/backend/security/authorization/roles.py`:

```typescript
// Admin-only entities (user, project, settings)
canRead: userStore.is_admin,
canCreate: userStore.is_admin,
canEdit: userStore.is_admin,
canDelete: userStore.is_admin,

// Auditor+ entities (target, task, vulnerability)
canRead: userStore.is_auditor, // Reader, Auditor, Admin
canCreate: userStore.is_auditor, // Auditor, Admin
canEdit: false, // No direct edit (use owner permissions if applicable)
canDelete: userStore.is_auditor, // Auditor, Admin

// Reader+ entities (findings, hosts, ports)
canRead: true, // All authenticated users
canCreate: userStore.is_auditor,
canEdit: userStore.is_auditor,
canDelete: userStore.is_auditor,

// Owner-controlled entities (wordlist, process, note, report)
canRead: userStore.is_auditor, // Or appropriate role level
canCreate: userStore.is_auditor,
canEdit: (item) => userStore.is_admin || userStore.isOwner(item, "owner"),
canDelete: (item) => userStore.is_admin || userStore.isOwner(item, "owner"),

// Special cases (telegramchat uses "user" field)
canEdit: (item) => userStore.is_admin || userStore.isOwner(item, "user"),
canDelete: (item) => userStore.is_admin || userStore.isOwner(item, "user"),
```

### 7. Constants and Dynamic Options

#### Static constants — import from `~/constants`

All enum values with UI metadata (icons, colors, labels) live in `/frontend/app/constants/`. Always import from `~/constants` (the barrel `index.ts` re-exports everything):

```typescript
import { stages, intensities, wordlistTypes, portStatuses, portProtocols,
         triageStatuses, findingTypes, targetTypes, roles, executionStatuses,
         reportFormats, reportStatuses, pathTypes, osintDataTypes, hostOS,
         authenticationTypes, alertItems, severities } from "~/constants";
```

Use them directly in filters and forms:

```typescript
filters: [
  { key: "stage", label: "Stage", type: "select", options: stages },
  { key: "intensity", label: "Intensity", type: "select", options: intensities },
  { key: "status", label: "Status", type: "select", options: portStatuses },
],
```

#### Dynamic options — use `useOptions()`

For dropdowns that need API calls (users, tools, configurations, processes, targets, tasks, findings), use the `useOptions()` composable. Populate `Ref<FilterOption[]>` on mount:

```typescript
import type { FilterOption } from "~/types/crud";

const options = useOptions();
const userOptions = ref<FilterOption[]>([]);
const toolOptions = ref<FilterOption[]>([]);
const targetOptions = ref<FilterOption[]>([]);

onMounted(() => {
  options.users(userOptions, { role: "Admin", is_active: true });
  options.tools(toolOptions);
  options.targets(targetOptions, { project: route.params.project_id });
});
```

Available `useOptions()` methods:
- `options.users(ref, queryParams?)` — list users
- `options.tools(ref, queryParams?)` — list tools
- `options.configurations(ref, queryParams?)` — list tool configurations
- `options.processes(ref, queryParams?)` — list processes
- `options.targets(ref, queryParams?)` — list targets
- `options.tasks(ref, queryParams?)` — list tasks
- `options.osint(ref, queryParams?)` — list OSINT findings
- `options.hosts(ref, queryParams?)` — list hosts
- `options.ports(ref, queryParams?)` — list ports
- `options.technologies(ref, queryParams?)` — list technologies
- `options.credentials(ref, queryParams?)` — list credentials
- `options.vulnerabilities(ref, queryParams?)` — list vulnerabilities
- `options.exploits(ref, queryParams?)` — list exploits

#### Cross-component project state — `useCurrentProject()`

The `useCurrentProject()` composable provides reactive access to the currently open project via Nuxt's `useState`. It is set by the project layout and available anywhere in the project subtree:

```typescript
const { currentProject, setCurrentProject } = useCurrentProject();

// Read the current project (may be null until the layout hydrates)
console.log(currentProject.value?.id);

// Update it (done by the layout — only call this if you own the layout)
setCurrentProject(project);
```

Because it uses `useState("current-project")`, all components in the same SSR/client context share the same reactive reference — no prop drilling or Pinia store needed for basic project access.

#### Auto-imported utility functions

Everything exported from `/frontend/app/utils/` is auto-imported by Nuxt — no import statement needed:

- `httpStatusColor(status: number)` — color string for an HTTP status code
- `getPortIcon(port: number, serviceName?)` — Lucide icon class for a port/service
- `getUserDisplayName(user: User)` — first name, username, or email fallback
- `getNoteRelatedEntity(note: Note)` — resolves a note's linked entity
- `getTaskName(task: Task, includeTarget?)` — human-readable task label
- `firstUpper(value: string)` — capitalize first letter
- `truncateText(text, maxLength?, truncateWithSpaces?)` — smart truncation
- `duration(startDate, endDate)` — formatted duration string
- `smartLowerCase(text)` — lowercase while preserving acronyms (API, HTTP, CVE, etc.)
- `copyText(text, message?)` — copies text to clipboard and shows a toast notification
- `copyLink()` — copies the current URL to clipboard
- `formatCount(n: number)` — compact number formatting: `1200000` → `"1.2M"`, `1500` → `"1.5K"`, `42` → `"42"`. Use in table cells and chart tick labels
- `getFindingDropdownActions(finding, fixVerb, unfixVerb, isTriageable, onFix, onRestore, onTriage)` — standard fix/triage dropdown actions for findings
- `getOSINTDropdownActions(finding, api)` — "Create target" action for OSINT findings of type IP/Domain
- `getExposureWindow(finding)` — returns sorted array of `{ date, tools[] }` objects from execution history

## Findings Listing Page Pattern

For finding-type entities (OSINT, hosts, ports, paths, credentials, vulnerabilities, exploits, technologies), use `FindingsMultiple` (at `components/findings/multiple.vue`) instead of `CrudPage` directly. Rekono provides ready-made wrappers for the main types.

### Using an existing Findings wrapper

For entities that already have a wrapper (`FindingsOsint`, `FindingsPorts`, `FindingsPaths`, `FindingsCredentials`, `FindingsVulnerabilities`, `FindingsTechnologies`, `FindingsExploits`), pages under `projects/[project_id]/` are trivial:

```vue
<template>
  <FindingsPorts />
</template>

<script setup lang="ts">
definePageMeta({ layout: "project" });
</script>
```

The component reads `project_id` from the route automatically.

Some wrappers also accept props to filter by a parent entity — for example, `FindingsPorts :host="hostId"` shows only ports for a specific host. Check the wrapper's props before creating a new one.

### Creating a new Findings wrapper

For a new finding type, create `components/findings/[type].vue` wrapping `FindingsMultiple`:

```vue
<template>
  <FindingsMultiple
    endpoint="/api/vulnerabilities/"
    entity-name="Vulnerability"
    entity-name-plural="Vulnerabilities"
    icon="i-lucide-bug"
    :columns="columns"
    :filters="filters"
    :ordering="['id', 'name', 'severity', { id: 'cve', label: 'CVE' }]"
    :visibility="{ description: false }"
    :extra-dropdown-actions="extraActions"
    is-triageable
  />
</template>

<script setup lang="ts">
import type { CrudConfig, DropdownAction } from "~/types/crud";

const table = useTable();

const columns: CrudConfig["tableColumns"] = [
  {
    accessorKey: "name",
    header: "Name",
    icon: "i-lucide-case-sensitive",
    cell: ({ row }) => table.valueCell(row.getValue("name")),
  },
  // ... additional columns specific to this finding type
];

const filters: CrudConfig["filters"] = [
  // ... additional filters for this type
];

function extraActions(item: Record<string, unknown>): DropdownAction[] {
  return [
    // ... custom actions for this type
  ];
}
</script>
```

### FindingsMultiple props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `endpoint` | `string` | ✅ | API endpoint for this finding type |
| `entityName` | `string` | ✅ | Singular entity name |
| `entityNamePlural` | `string` | ✅ | Plural entity name |
| `icon` | `string` | ✅ | Lucide icon class |
| `columns` | `CrudConfig["tableColumns"]` | — | Type-specific table columns |
| `filters` | `CrudConfig["filters"]` | — | Type-specific filters |
| `ordering` | `CrudConfig["ordering"]` | — | Available ordering fields |
| `visibility` | `CrudConfig["tableColumnsVisibility"]` | — | Columns hidden by default |
| `isTriageable` | `boolean` | — | Show triage actions (status, comment, date) |
| `isAsset` | `boolean` | — | Mark as asset (affects fix modal behavior — "Dismiss"/"Restore") |
| `customFixVerb` | `string` | — | Override the default fix verb (defaults to "Fix" or "Dismiss" for assets) |
| `extraDropdownActions` | `(item) => DropdownAction[]` | — | Additional row dropdown actions |
| `customDefaultFilters` | `Record<string, unknown>` | — | Pre-applied default GET filters |
| `headerHideTitle` | `boolean` | — | Hide the header title (for embedded views) |

### What FindingsMultiple provides automatically

- **Status column**: triage status badge + auto-fix detection with tooltip (who fixed, when)
- **Scanners column**: tool icons + execution count per finding
- **Exposure Window column**: date range of executions, clickable to show a modal chart
- **HackTricks link column**: external research link (when integration enabled)
- **Common filters**: Target, Task, Tool, Triage Status, Fixed, Auto-Fixed, From user input
- **Triage modal**: `FindingsModalTriage` (when `isTriageable`)
- **Fix modal**: `FindingsModalFix`
- **Notes integration**: `NotesDropdown` per row
- **Permissions**: `canCreate: false`, `canEdit: false`, `canDelete: false` — findings are read-only; modification goes through triage/fix modals
- **Item link**: navigates to `/projects/${project}/[entityNamePlural]/${id}` on row click

## Finding Detail Page Pattern

For pages showing a single finding (e.g. `/projects/[id]/vulnerabilities/[vuln_id]`), use `FindingsSingle`. This is a dedicated pattern entirely separate from listing pages.

### Basic structure

```vue
<template>
  <FindingsSingle
    :loading="loading"
    :icon="icon"
    :api="api"
    :title="entity?.name || ''"
    :finding="entity"
    entity-name="MyEntity"
    is-triageable
    fix-verb="Fix"
    @update="fetch()"
  >
    <template #metadata>
      <!-- Metadata fields rendered in a 3-column responsive grid -->
    </template>
    <template #description>
      <!-- Short description shown below the title/status bar -->
    </template>
    <template #post-metadata>
      <!-- Full-width content after the metadata grid (e.g. long description, remediation) -->
    </template>
    <template #custom>
      <!-- Additional UPageCard sections below the main card (related findings, charts, etc.) -->
    </template>
  </FindingsSingle>
</template>

<script setup lang="ts">
definePageMeta({ layout: "project" });

const api = useApi("/api/my-entities/");
const route = useRoute();
const entity = ref();
const loading = ref(true);

function fetch() {
  loading.value = true;
  api
    .get(`${route.params.entity_id}/`)
    .then((response) => {
      entity.value = response;
    })
    .finally(() => {
      loading.value = false;
    });
}

onMounted(fetch);
</script>
```

### FindingsSingle props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `api` | `typeof useApi` | ✅ | API instance for the finding's endpoint |
| `title` | `string` | ✅ | Main title shown in the header (the finding's primary identifier) |
| `entityName` | `string` | ✅ | Singular entity name — used in modals and dropdown labels |
| `fixVerb` | `string` | ✅ | Verb for the fix action: `"Fix"` (vulnerabilities/credentials) or `"Discard"` (assets) |
| `finding` | `Finding` | — | The finding object; page renders nothing until this is set |
| `loading` | `boolean` | — | Shows a progress bar at the top while fetching |
| `icon` | `string` | — | Lucide icon class shown next to the title |
| `iconColor` | `string` | — | Tailwind color name for the icon (e.g. `"orange"`, `"success"`) |
| `isTriageable` | `boolean` | — | Enable triage modal and show triage status |
| `isAsset` | `boolean` | — | Mark as asset (affects fix modal copy and behavior) |
| `disableTitleCopy` | `boolean` | — | Hide the copy button next to the title |
| `customDropdownActions` | `DropdownAction[]` | — | Additional actions in the `⋯` dropdown |

### FindingsSingle slots

| Slot | Location | Description |
|------|----------|-------------|
| `#description` | Below title/status bar | Short entity description text |
| `#metadata` | 3-col responsive grid | Key-value metadata pairs (use `<div class="flex items-center gap-2 flex-wrap">`) |
| `#post-metadata` | After the grid, inside the card | Full-width content: long descriptions, remediation text, etc. |
| `#custom` | Below the main card | Additional `UPageCard` sections for related findings, charts, etc. |

### Metadata field pattern

Each metadata item in `#metadata` follows this pattern:

```vue
<template #metadata>
  <!-- Simple label + value -->
  <div v-if="entity.fieldName" class="flex items-center gap-2 flex-wrap">
    <span class="text-muted">Label:</span>
    <span class="text-base">{{ entity.fieldName }}</span>
  </div>

  <!-- Value with copy button -->
  <div v-if="entity.cve" class="flex items-center gap-2 flex-wrap">
    <span class="text-muted">CVE:</span>
    <span class="text-base">{{ entity.cve }}</span>
    <UButton
      icon="i-lucide-copy"
      color="neutral"
      variant="ghost"
      size="xs"
      @click="copyText(entity.cve)"
    />
  </div>

  <!-- Badge value -->
  <div v-if="entity.severity" class="flex items-center gap-2 flex-wrap">
    <span class="text-muted">Severity:</span>
    <UBadge :color="severityConfig.color" variant="subtle">
      <UIcon :name="severityConfig.icon" class="mr-1 text-lg" />
      {{ entity.severity }}
    </UBadge>
  </div>

  <!-- Metadata component for related entity link -->
  <FindingsMetadataHost :host="entity.port?.host" />
  <FindingsMetadataPort :port="entity.port" />
  <FindingsMetadataTechnology :technology="entity.technology" />
  <FindingsMetadataVulnerability :vulnerability="entity.vulnerability" />
</template>
```

### Metadata helper components

These components render a labelled link to the related entity's detail page. They handle the `v-if` guard internally — pass `undefined` safely.

| Component | Prop | What it renders |
|-----------|------|-----------------|
| `FindingsMetadataHost` | `:host="Host"` | OS icon + IP/domain, links to `/hosts/[id]` |
| `FindingsMetadataPort` | `:port="Port"` | Port icon + port number, links to `/ports/[id]` |
| `FindingsMetadataTechnology` | `:technology="Technology"` | Technology name, links to `/technologies/[id]` |
| `FindingsMetadataVulnerability` | `:vulnerability="Vulnerability"` | CVE or name, links to `/vulnerabilities/[id]` |

### Related findings sections

Embed existing finding wrappers in the `#custom` slot to show related entities:

```vue
<template #custom>
  <UPageCard
    v-if="entity.port?.length > 0"
    title="Ports"
    variant="outline"
    :ui="{ root: 'overflow-x-auto' }"
  >
    <FindingsPorts :host="entity.id" />
  </UPageCard>
  <UPageCard
    v-if="entity.vulnerability?.length > 0"
    title="Vulnerabilities"
    variant="outline"
    :ui="{ root: 'overflow-x-auto' }"
  >
    <FindingsVulnerabilities :port="entity.id" />
  </UPageCard>
</template>
```

### Fix verb semantics

- `fix-verb="Fix"` — for vulnerabilities, credentials, exploits: "Fix"/"Reopen" cycle
- `fix-verb="Discard"` + `is-asset` — for hosts, ports, paths, technologies: "Discard"/"Restore" cycle

### What FindingsSingle provides automatically

- Loading progress bar (controlled by `:loading`)
- Title with optional copy button, icon, and status badge
- Notes dropdown (`NotesDropdown`) in the header actions
- External links dropdown (HackTricks, reference, DefectDojo) when available
- Auditor `⋯` dropdown with fix/restore/triage actions
- Exposure Window card showing executions over time (auto-hidden for user-input findings)
- Fix modal (`FindingsModalFix`) and triage modal (`FindingsModalTriage`)

### Integration-conditional content

Some detail pages show extra sections only when integrations are enabled. Use `useIntegrationsStore` and call the relevant fetch action in `onMounted`:

```vue
<script setup lang="ts">
import { useIntegrationsStore } from "~/store/integrations";

const integrations = useIntegrationsStore();

onMounted(() => {
  fetch();
  integrations.fetchVirusTotal(); // or fetchHackTricks(), fetchDefectDojo()
});
</script>
```

Then gate content on `integrations.virustotal?.integration?.enabled` (or `.hacktricks?.enabled`, `.defectdojo?.integration?.enabled`):

```vue
<UPageCard
  v-if="host.total_analysis > 0 && integrations.virustotal?.integration?.enabled"
  title="Malware Analysis"
  variant="outline"
>
  <FindingsHostsMetricsMalware :host="host" />
</UPageCard>
```

### Complete example — vulnerability detail page

```vue
<template>
  <FindingsSingle
    :loading="loading"
    :icon="vulnerability?.trending ? 'i-lucide-flame' : undefined"
    icon-color="orange"
    :api="api"
    :title="vulnerability?.name || vulnerability?.cve || ''"
    :finding="vulnerability"
    entity-name="Vulnerability"
    is-triageable
    fix-verb="Fix"
    @update="fetch()"
  >
    <template #metadata>
      <FindingsMetadataHost :host="port?.host" />
      <FindingsMetadataPort :port="port" />
      <FindingsMetadataTechnology :technology="vulnerability.technology" />
      <div v-if="vulnerability.severity" class="flex items-center gap-2 flex-wrap">
        <span class="text-muted">Severity:</span>
        <UBadge :color="severityConfig.color" variant="subtle">
          <UIcon :name="severityConfig.icon" class="mr-1 text-lg" />
          {{ vulnerability.severity }}
        </UBadge>
      </div>
      <div v-if="vulnerability.cve" class="flex items-center gap-2 flex-wrap">
        <span class="text-muted">CVE:</span>
        <span class="text-base">{{ vulnerability.cve }}</span>
        <UButton icon="i-lucide-copy" color="neutral" variant="ghost" size="xs"
          @click="copyText(vulnerability.cve)" />
      </div>
    </template>
    <template #post-metadata>
      <UPageCard v-if="vulnerability.description" variant="ghost" class="mt-5">
        <span class="text-base">{{ vulnerability.description }}</span>
      </UPageCard>
      <UPageCard v-if="vulnerability.remediation" title="Remediation" variant="ghost">
        <span class="text-base">{{ vulnerability.remediation }}</span>
      </UPageCard>
    </template>
    <template #custom>
      <UPageCard v-if="vulnerability.exploit.length > 0" title="Exploits"
        variant="outline" :ui="{ root: 'overflow-x-auto' }">
        <FindingsExploits :vulnerability="vulnerability.id" />
      </UPageCard>
    </template>
  </FindingsSingle>
</template>

<script setup lang="ts">
import { severities } from "~/constants";

definePageMeta({ layout: "project" });

const api = useApi("/api/vulnerabilities/");
const route = useRoute();
const vulnerability = ref();
const port = ref();
const severityConfig = ref();
const loading = ref(true);

function fetch() {
  loading.value = true;
  api
    .get(`${route.params.vulnerability_id}/`)
    .then((response) => {
      vulnerability.value = response;
      port.value = response.technology?.port || response.port;
      severityConfig.value = severities.find((s) => s.value === response.severity);
    })
    .finally(() => { loading.value = false; });
}

onMounted(fetch);
</script>
```

## Findings Counters

Rekono provides two ready-made components for displaying finding counts as summary cards.

### `FindingsCounterAll`

Renders a responsive grid of counter cards for **all** finding types. Each card shows the type icon, name, and live count. Hidden when every count is zero and loading is complete.

```vue
<FindingsCounterAll
  :project-id="route.params.project_id"
  only-active
/>
```

| Prop | Type | Description |
|------|------|-------------|
| `projectId` | `string \| number` | Filter by project |
| `taskId` | `string \| number` | Filter by task (mutually exclusive with projectId) |
| `onlyActive` | `boolean` | Show only unfixed / true-positive-or-untriaged findings |

The component exposes a `fetch()` method via `defineExpose` so a parent can trigger a refresh: `countersRef.value?.fetch()`.

### `FindingsCounterSingle`

Renders a single counter card for one named finding type. Used in metrics sub-pages to pair a big number with charts.

```vue
<FindingsCounterSingle
  class="w-60 h-40"
  :project-id="project"
  finding-name-plural="Vulnerabilities"
  only-active
  is-triageable
/>
```

| Prop | Type | Description |
|------|------|-------------|
| `findingNamePlural` | `string` | Must match the `plural` field in `findingTypes` constant (e.g. `"Vulnerabilities"`, `"Hosts"`) |
| `projectId` | `string \| number` | Filter by project |
| `taskId` | `string \| number` | Filter by task |
| `onlyActive` | `boolean` | Show only unfixed findings |
| `isTriageable` | `boolean` | When combined with `onlyActive`, also filters out False Positive / Won't Fix |

## Metrics Page Pattern

Metrics pages visualize aggregated finding data. Use this pattern when building chart-heavy dashboards rather than CRUD tables. The global entry point is `pages/metrics.vue`; the project-scoped one is `pages/projects/[project_id]/metrics.vue` — both simply render `<MetricsIndex />`.

### Component tree

```
components/metrics/
├── index.vue            ← hub: fetches counts, decides which tabs to show
├── evolution.vue        ← line chart: findings over time
├── charts/
│   ├── bar.vue          ← reusable stacked bar chart (Unovis)
│   └── half-donut.vue   ← reusable donut chart (Unovis)
├── hosts/
│   ├── index.vue        ← tab: OS distribution + vulnerability heat
│   ├── locations.vue
│   ├── os.vue
│   └── vulnerabilities.vue
├── ports/
│   ├── index.vue
│   └── services.vue
├── technologies/
│   ├── index.vue
│   └── names.vue
├── vulnerabilities/
│   ├── index.vue        ← FindingsCounterSingle + severity/CVE/CWE charts
│   ├── severity.vue
│   ├── cve.vue
│   └── cwe.vue
├── exploits/
│   ├── index.vue
│   └── coverage.vue
├── triage.vue
└── others.vue
```

### index.vue pattern

`MetricsIndex` fetches a count-of-1 for each finding type on mount, builds a reactive `counts` object (`{ value, loading }` per type), and derives `tabs` as the filtered subset that have data or are still loading. This prevents showing empty tabs.

```vue
<MetricsIndex />
```

The component passes `:project="$route.params.project_id"` down to each tab. If no project param is present (global page), counts are fetched without a project filter.

### Creating a new metrics sub-component

Each sub-component receives `:project` as a prop and owns its own data fetching:

```vue
<template>
  <MetricsChartsBar
    title="Vulnerabilities by Severity"
    :loading="loading"
    :data="data"
    :series="[
      { label: 'Critical', y: (d) => d.critical, color: 'var(--color-red-500)' },
      { label: 'High',     y: (d) => d.high,     color: 'var(--color-orange-500)' },
    ]"
    :y-label="(item) => item.name"
    :tooltip="(d) => `<b>${d.name}</b>: ${d.critical} critical`"
    orientation="horizontal"
  />
</template>

<script setup lang="ts">
const props = defineProps<{ project?: string | number }>();
const api = useApi("/api/stats/vulnerabilities-by-severity/");
const data = ref([]);
const loading = ref(true);

onMounted(() => {
  api.list("", props.project ? { project: props.project } : {})
    .then((r) => (data.value = r.results ?? r))
    .finally(() => (loading.value = false));
});
</script>
```

### `MetricsChartsBar` props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `title` | `string` | — | Card title |
| `loading` | `boolean` | — | Shows spinner while true |
| `data` | `Array<unknown>` | — | Raw data items |
| `series` | `BarSeries[]` | — | Each series: `{ label, y, color, legendColor? }` |
| `yLabel` | `(item) => string` | — | Category axis tick label |
| `tooltip` | `(d) => string \| null` | — | HTML string for hover tooltip |
| `onBarClick` | `(d) => void` | — | Click handler for a bar |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | Bar direction |
| `barHeight` | `number` | `40` | Pixel height per bar (or chart height for vertical) |
| `barPadding` | `number` | `0.2` | Spacing ratio between bars |

`BarSeries.color` can be a string or a function `(d) => string` for per-item colors.

### `MetricsChartsHalfDonut` props

Used for percentage-style breakdowns (e.g. triage status). See `components/metrics/charts/half-donut.vue` for the full prop list.

### FindingsCounterSingle in metrics

Inside entity-specific metric tabs, pair a `FindingsCounterSingle` counter with charts side-by-side:

```vue
<div class="flex flex-row flex-wrap items-start justify-between w-full">
  <FindingsCounterSingle
    class="w-60 h-40"
    :project-id="project"
    finding-name-plural="Vulnerabilities"
    only-active
    is-triageable
  />
  <MetricsVulnerabilitiesSeverity :project="project" class="flex-1 ml-6" />
</div>
```

## DefectDojo Integration Components

These components handle the DefectDojo integration UI. They self-guard: they render nothing when the integration is disabled or unavailable, so it's always safe to include them and let the integration store decide visibility.

### `DefectdojoModal`

A modal button + form for enabling/disabling DefectDojo sync on a project or target. The trigger is a DefectDojo avatar button shown only when `integrations.defectdojo.integration?.enabled && integrations.defectdojo.settings?.is_available`.

```vue
<DefectdojoModal :sync="currentProject.defectdojo_sync" @update="fetch()" />
```

| Prop | Type | Description |
|------|------|-------------|
| `sync` | `DefectDojoSync \| undefined` | Existing sync config. Pass `undefined` for "enable" mode, the object for "edit/disable" mode |

Emits `update` after a successful enable or disable so the parent can re-fetch the project/target.

The modal form fields: `product_id` (required), `engagement_id` (optional, auto-created per target if empty), `reimport` (checkbox), `close_old_findings` (checkbox). All fields are disabled in edit mode — the sync config is immutable after creation; users can only disable and re-create it.

### `DefectdojoLink`

An external link button to a DefectDojo entity (product, engagement, finding, etc.). Renders nothing if the server is unavailable or `id` is undefined.

```vue
<!-- Avatar style (default) -->
<DefectdojoLink entity="product" :id="sync.product_id" />

<!-- Icon style -->
<DefectdojoLink entity="engagement" :id="sync.engagement_id" icon="i-lucide-external-link" size="sm" />
```

| Prop | Type | Description |
|------|------|-------------|
| `entity` | `string` | DefectDojo entity type — becomes the URL path segment (`product`, `engagement`, etc.) |
| `id` | `number \| undefined` | Entity ID. Component renders nothing when undefined |
| `icon` | `string \| undefined` | If set, shows a Lucide icon instead of the DefectDojo avatar |
| `size` | `string \| undefined` | Avatar size (`"sm"`, `"xl"`, etc.) — only used when `icon` is not set |

### DefectDojo conditional table column

For entity tables that should show a DefectDojo column when the integration is active, use a spread conditional pattern. The column is conditionally added and its visibility is tied to whether the integration is enabled:

```typescript
import { h, resolveComponent } from "vue";
import { useIntegrationsStore } from "~/store/integrations";

const integrations = useIntegrationsStore();
onMounted(integrations.fetchDefectDojo);

const config: CrudConfig<Target> = reactive({
  tableColumns: [
    // ... regular columns ...
    ...(integrations.defectdojo?.settings?.is_available
      ? [
          {
            accessorKey: "defectdojo",
            header: "DefectDojo",
            avatar: { src: integrations.defectdojo?.integration?.icon },
            cell: ({ row }) =>
              row.original.defectdojo_sync?.engagement_id
                ? h(resolveComponent("DefectdojoLink"), {
                    entity: "engagement",
                    id: row.original.defectdojo_sync?.engagement_id,
                    size: "sm",
                  })
                : table.noDataCell,
          },
        ]
      : []),
  ] as CrudTableColumn<YourModel>[],
  tableColumnsVisibility: {
    // ... other visibility ...
    defectdojo: integrations.defectdojo?.integration?.enabled,
  },
});
```

Key points:
- Spread the column conditionally on `is_available` so it only exists in the DOM when the feature is configured
- Set `tableColumnsVisibility.defectdojo` to `integration?.enabled` so it starts hidden when sync is configured but not active
- Use `h(resolveComponent("DefectdojoLink"), props)` inside `cell` — component refs in `h()` require `resolveComponent`
- Use `table.noDataCell` (not a function call — it's a pre-built VNode) when the entity has no DefectDojo link yet

## Common Patterns

### Grid View with Cards
```vue
<template>
  <CrudPage :config="config">
    <template #item="{ item }">
      <UPageCard
        :title="item.name"
        :description="item.description"
        variant="subtle"
        spotlight
        class="cursor-pointer"
        @click="navigateTo(`/items/${item.id}`)"
      >
        <template #leading>
          <UAvatar v-if="item.icon" :src="item.icon" />
          <UIcon v-else name="i-lucide-default" class="text-xl text-primary" />
        </template>
        <UBadge
          v-if="item.status === 'active'"
          icon="i-lucide-check"
          label="Active"
          color="success"
          class="absolute top-4 right-4"
        />
      </UPageCard>
    </template>
  </CrudPage>
</template>
```

### Table with Custom Actions
```typescript
customDropdownActions: (item) => [
  {
    label: "View Details",
    icon: "i-lucide-eye",
    onSelect: (item) => navigateTo(`/items/${item.id}`),
  },
  {
    label: "Duplicate",
    icon: "i-lucide-copy",
    onSelect: (item) => duplicateItem(item),
  },
],
```

### Like Functionality
```vue
<!-- In table cell or card -->
<CrudLikes
  size="lg"
  :item-id="item.id"
  :endpoint="config.endpoint"
  :liked="item.liked"
  :count="item.likes"
  @update="(liked: boolean, count: number) => {
    item.liked = liked;
    item.likes = count;
  }"
/>
```

### File Upload Forms
```typescript
createFormFields: [
  {
    key: "file",
    label: "File",
    type: "file",
    required: true,
    fileUploadLabel: "Upload file",
    fileUploadDescription: "Text file up to 10 MB",
    accept: "text/plain",
    icon: "i-lucide-file",
  },
],
```

## Detail/Entity Page Pattern

Beyond listing/CRUD pages, Rekono uses **entity detail pages** — dedicated pages for a single entity instance (e.g., a specific target). These pages use `CrudHeader` standalone (outside `CrudPage`) as a large title header, then embed reusable section components below it.

### Structure

```vue
<template>
  <div>
    <CrudHeader
      :api="api"
      :config="{
        entityNamePlural: target?.target,
        headerIcon: target ? targetTypes.find((t) => t.value === target.type)?.icon : undefined,
      }"
      title-size-class="text-3xl"
    >
      <template #header-actions>
        <TasksButton
          v-if="userStore.is_auditor"
          :project="{ id: parseInt($route.params.project_id) }"
          :target="{ id: parseInt($route.params.target_id) }"
        />
        <UDropdownMenu
          :items="[{ label: 'Generate a report', icon: 'i-lucide-file-text', color: 'info', onSelect: () => { showReportModal = true } }]"
        >
          <UButton icon="i-lucide-plus" variant="solid" color="info" />
        </UDropdownMenu>
        <ReportsButton v-model:open="showReportModal" :target-id="parseInt($route.params.target_id)" only-modal />
      </template>
    </CrudHeader>
    <div class="space-y-14">
      <!-- Each section component wraps its own CrudPage -->
      <TargetPorts />
      <HttpHeaders :target="parseInt($route.params.target_id)" :can-read="true" :can-edit="userStore.is_auditor" ... />
    </div>
  </div>
</template>

<script setup lang="ts">
import { targetTypes } from "~/constants";

const userStore = useUserStore();
const route = useRoute();
const api = useApi("/api/");  // Generic API instance just for the header fetch
const target = ref();
const showReportModal = ref(false);

onMounted(() => {
  api.get(`targets/${route.params.target_id}/`).then((response) => {
    target.value = response;
  });
});
</script>
```

Key points:
- `entityNamePlural` shows the entity's actual value (e.g., `target?.target` for the IP/domain) as the page title
- `headerIcon` uses a dynamic icon derived from entity properties (e.g., target type) — import the relevant constant from `~/constants`
- `title-size-class="text-3xl"` makes the header larger than the default `text-2xl`
- When `#header-actions` slot is provided, the `state`, `table`, and `openCreateModal` props on `CrudHeader` are not needed — the slot replaces all default toolbar content entirely
- Section components go inside `<div class="space-y-14">` for consistent vertical spacing

### Section/Sub-page Components

Each section in the detail page is a self-contained reusable component wrapping `CrudPage`. These accept permission props and a parent entity ID, so they can be embedded anywhere:

```vue
<template>
  <div>
    <CrudPage ref="page" :config="config">
      <template #before>
        <UAlert color="warning" variant="subtle" icon="i-lucide-shield"
          description="Don't add sensitive information here" class="mb-4" />
      </template>
      <template v-if="userStore.is_auditor" #actions="{ item }">
        <TasksButton :project="{ id: parseInt(route.params.project_id) }" :target-port="item" />
      </template>
    </CrudPage>

    <!-- Secondary modals for related entities, placed outside CrudPage -->
    <CrudDeleteModal
      :open="deleteRelatedOpen"
      :item="selectedItem?.relatedEntity"
      :config="{ entityName: 'RelatedEntity', deleteMessage: ... }"
      :api="relatedApi"
      @open="(open) => (deleteRelatedOpen = open)"
      @deleted="page.fetch()"
    />
    <CrudFormModal
      :open="addRelatedOpen"
      :item="selectedItem"
      :config="addRelatedConfig"
      title="Add Related Entity"
      submit-label="Save"
      @open="(open) => (addRelatedOpen = open)"
      @submit="() => page.fetch()"
    />
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  target?: number;
  canRead: boolean;
  canCreate: boolean;
  canEdit: boolean;
  canDelete: boolean;
  showAccessDeniedError?: boolean;
}>();

const page = ref();  // ref to CrudPage — exposes page.fetch() for external refresh
const relatedApi = useApi("/api/related-entities/");
const deleteRelatedOpen = ref(false);
const addRelatedOpen = ref(false);
const selectedItem = ref();

const config: CrudConfig = reactive({
  endpoint: "/api/items/",
  defaultFilters: { target: props.target },   // Filters GET (list) requests
  defaultBody: { target: props.target },       // Added to POST (create) body
  canRead: props.canRead,
  canCreate: props.canCreate,
  canEdit: props.canEdit,
  canDelete: props.canDelete,
  showAccessDeniedError: props.showAccessDeniedError,
  customDropdownActions: (item) => {
    if (!userStore.is_auditor) return [];
    return [
      item.relatedEntity
        ? {
            label: "Remove",
            icon: "i-lucide-trash",
            color: "error",
            onSelect: (item) => { selectedItem.value = item; deleteRelatedOpen.value = true; },
          }
        : {
            label: "Add",
            icon: "i-lucide-plus",
            color: "success",
            onSelect: (item) => { selectedItem.value = item; addRelatedOpen.value = true; },
          },
    ];
  },
  // ... rest of config
});
</script>
```

### `defaultBody` vs `defaultFilters`

These serve different purposes in `CrudConfig`:
- **`defaultFilters`**: Added as query params to GET (list) requests. Filters results to show only the parent entity's children.
- **`defaultBody`**: Added to the POST request body when creating a new item. Sets the parent relationship on creation.
- For child-entity section components, set both to the same parent ID: `{ target: route.params.target_id }`

### `customDropdownActions` with Conditional Logic

`customDropdownActions` can return different actions based on item state, opening external modals:

```typescript
customDropdownActions: (item: MyModel) => {
  if (!userStore.is_auditor) return [];
  return [
    item.authentication
      ? {
          label: "Remove authentication",
          icon: "i-lucide-lock-keyhole-open",
          color: "error",
          onSelect: (item: MyModel) => {
            selectedItem.value = item;
            deleteAuthOpen.value = true;
          },
        }
      : {
          label: "Add authentication",
          icon: "i-lucide-key",
          color: "success",
          onSelect: (item: MyModel) => {
            selectedItem.value = item;
            addAuthOpen.value = true;
          },
        },
  ];
},
```

## CrudPage Slots

`CrudPage` exposes several slots for customization:

| Slot | Description |
|------|-------------|
| `#before` | Content rendered above the table/grid (alerts, info banners). Receives `{ state }`. |
| `#actions="{ item }"` | Per-row custom action buttons rendered alongside the default edit/delete buttons. |
| `#header-actions` | Replaces the entire default header toolbar (search, filters, ordering, create button). |
| `#header-leading` | Content prepended before the icon and title in the header. |
| `#content` | Replaces the entire content area (table/grid + pagination). |
| `#item="{ item, onEdit, onDelete }"` | Grid card template — only applicable when `useGrid: true`. |

The `#before` slot is the right place for contextual alerts above the table:
```vue
<CrudPage :config="config">
  <template #before>
    <UAlert color="warning" variant="subtle" icon="i-lucide-shield"
      description="Caution: changes here affect all scans" class="mb-4" />
  </template>
</CrudPage>
```

The `#actions` slot adds per-row buttons next to the default edit/delete:
```vue
<CrudPage :config="config">
  <template #actions="{ item }">
    <TasksButton :project="{ id: projectId }" :target-port="item" />
  </template>
</CrudPage>
```

## Standalone Modals

`CrudFormModal` and `CrudDeleteModal` can be used outside `CrudPage` for secondary entity operations (e.g., managing a related sub-entity from within a parent entity's section).

### CrudFormModal standalone

```vue
<CrudFormModal
  :open="addOpen"
  :item="selectedItem"
  :config="{
    entityName: 'Authentication',
    editForm: resolveComponent('FormAuthentication'),
    endpoint: '/api/authentications/',
  }"
  :api="authApi"
  title="Add Authentication"
  submit-label="Save"
  :ui="{ content: 'sm:max-w-6xl' }"
  @open="(open) => (addOpen = open)"
  @submit="() => page.fetch()"
/>
```

### CrudDeleteModal standalone

```vue
<CrudDeleteModal
  :open="deleteOpen"
  :item="selectedItem?.authentication"
  :config="{
    entityName: 'Authentication',
    deleteMessage: (auth) => buildDeleteMessage('authentication', auth.name),
  }"
  :api="authApi"
  @open="(open) => (deleteOpen = open)"
  @deleted="page.fetch()"
/>
```

Standalone modals need their **own `useApi()` instance** pointing at the related entity's endpoint, separate from the parent page's api.

### `resolveComponent()` in config

When referencing Vue components from inside `<script setup>` (outside the template), use `resolveComponent()`:

```typescript
const config = reactive({
  createForm: resolveComponent("FormTargetPort"),
  editForm: resolveComponent("FormAuthentication"),
});

// Also works in standalone ref configs:
const addAuthConfig = ref({
  entityName: "Authentication",
  endpoint: "/api/authentications/",
  editForm: resolveComponent("FormAuthentication"),
});
```

## Delete Messages

The `deleteMessage` field in `CrudConfig` accepts a function that returns the content shown in the delete confirmation dialog. Always use `buildDeleteMessage()` from `~/utils/delete.ts` (auto-imported by Nuxt — no import needed):

```typescript
// Signature
buildDeleteMessage(
  entityType: string,               // e.g. "wordlist", "scan", "target"
  targetEntity?: string,            // Label for the entity being deleted (shown in a neutral alert box)
  warningTitle?: string,            // Optional red warning box title
  warningDescription?: string,      // Optional red warning box body text
  verb?: string,                    // Default: "delete" — override for actions like "cancel"
): ComponentDetails[]
```

**Common patterns:**

```typescript
// Simple delete — show entity name in a box
deleteMessage: (wordlist: Wordlist) =>
  buildDeleteMessage("wordlist", wordlist.name),

// Custom verb (e.g. "cancel" for scans)
deleteMessage: (task: Task) =>
  buildDeleteMessage("scan", getTaskName(task, true), undefined, undefined, "cancel"),
deleteVerb: "Cancel",
deleteIcon: "i-lucide-x",

// With a red warning for cascading deletes
deleteMessage: (target: Target) =>
  buildDeleteMessage(
    "target",
    target.target,
    "Permanent deletion",
    "All associated data including assets, findings, and scans will be permanently deleted. This action cannot be undone.",
  ),
```

## Action Buttons

Rekono provides two reusable action button components for common operations:

### TasksButton
Opens the scan task creation modal pre-filled with context:
```vue
<TasksButton
  :project="{ id: parseInt($route.params.project_id) }"
  :target="{ id: parseInt($route.params.target_id) }"
  :target-port="item"
/>
```

### ReportsButton
By default renders a button that opens the report generation modal. With `only-modal`, renders just the modal controlled externally via `v-model:open`:
```vue
<!-- Default: button + modal -->
<ReportsButton :target-id="parseInt($route.params.target_id)" />

<!-- Modal only, opened by external state -->
<ReportsButton
  v-model:open="showReportModal"
  :target-id="parseInt($route.params.target_id)"
  only-modal
/>
```

## Additional CrudConfig Fields

| Field | Type | Description |
|-------|------|-------------|
| `tableCopyId` | `boolean` | Show/hide the copy-ID button per table row. Defaults to `true`. Set to `false` to hide it. |
| `headerIcon` | `string` | Icon shown next to the title in `CrudHeader`. Distinct from `icon` which is used in forms/empty states. |
| `showAccessDeniedError` | `boolean \| undefined` | When `canRead` is false, show a 403 error page. Defaults to `true`. Pass `false` for section components embedded in pages where silent access denial is preferred. |

## Best Practices

### 1. Follow Existing Conventions
- Use consistent naming for entities (singular/plural)
- Match icon patterns (`i-lucide-*` for most, `i-mdi-*` for specialized)
- Follow the same column structure and cell rendering patterns

### 2. Permission Security
- Always map frontend permissions to backend ViewSet permissions
- Use role-based access (`is_auditor`, `is_admin`)
- Implement owner-based permissions for user-created content

### 3. Performance
- Use reactive config objects for dynamic data
- Populate filter options in `onMounted()`
- Use pagination and proper default page sizes

### 4. User Experience
- Provide clear search placeholders
- Use appropriate icons for context
- Implement proper loading states
- Use consistent badge colors and variants

### 5. Integration
- Import static constants from `~/constants` (never define enum values inline in pages)
- Use `useOptions()` for dynamic dropdown options that require API calls
- Map form validation to Django serializer constraints

## Critical Implementation Details

### Permissions (Critical Updates)

#### Owner Permission Class
The correct owner permission class name is **`OwnerPermission`** (not OwnershipPermission):

```python
# Backend ViewSet example
permission_classes = [IsAuthenticated, RekonoModelPermission, OwnerPermission]
```

The OwnerPermission class handles ownership mapping for different models:
- Default: `owner` field with admin override enabled
- Special cases: `TelegramChat` uses `user` field, `Step` checks parent Process ownership
- Configuration in `/backend/security/authorization/permissions.py`

#### Admin vs Owner Pattern
For edit/delete operations, frontend must implement:

```typescript
canEdit: (item) => userStore.is_admin || userStore.isOwner(item, "owner"),
canDelete: (item) => userStore.is_admin || userStore.isOwner(item, "owner"),
```

#### Role-Based Permissions from `/backend/security/authorization/roles.py`
Key patterns for different entities:

**Admin-only entities**: `user`, `project`, `settings`
```typescript
canRead: userStore.is_admin,
canCreate: userStore.is_admin,
canEdit: userStore.is_admin,
canDelete: userStore.is_admin,
```

**Auditor+ entities**: `target`, `task`, `vulnerability`, `credential`
```typescript
canRead: userStore.is_auditor, // All roles can read
canCreate: userStore.is_auditor, // Auditor and Admin can create
canEdit: false, // No one can edit (handled by owner permissions if applicable)
canDelete: userStore.is_auditor, // Auditor and Admin can delete
```

**Reader+ entities**: `host`, `port`, `finding data`
```typescript
canRead: true, // All authenticated users (Reader, Auditor, Admin)
canCreate: userStore.is_auditor,
canEdit: userStore.is_auditor,
canDelete: userStore.is_auditor,
```

**Owner-controlled entities**: `wordlist`, `process`, `note`, `report`
```typescript
canRead: userStore.is_auditor, // Or role-specific
canCreate: userStore.is_auditor,
canEdit: (item) => userStore.is_admin || userStore.isOwner(item, "owner"),
canDelete: (item) => userStore.is_admin || userStore.isOwner(item, "owner"),
```

### Filtering (Critical Updates)

#### Filter Field Validation
**CRITICAL**: Check actual FilterSet class to see available filter fields:

Example from `/backend/projects/filters.py`:
```python
class ProjectFilter(FilterSet):
    # Custom filters
    tag = CharFilter(field_name="tags__name")
    defectdojo_product_type = NumberFilter(field_name="defectdojo_sync__product_type_id")
    owner_username = CharFilter(field_name="owner__username", lookup_expr="icontains")

    class Meta:
        model = Project
        fields = {
            "name": ["exact", "icontains"],
            "owner": ["exact"],
            "members": ["exact"],
            "defectdojo_sync": ["exact"],
        }
```

#### UI Relevance Filter Rules
1. **Search vs Filters**: Fields in `search_fields` should NOT be included as separate filters
2. **UI Relevance**: Only include filters relevant for UI users:
   - ✅ `tag`, `owner`, `status`, `category`
   - ❌ Internal IDs, system fields, or fields already searchable

Example filter mapping:
```typescript
filters: [
  {
    key: "owner", // Matches FilterSet field "owner"
    label: "Owner",
    type: "select" as const,
    options: userOptions, // Populated dynamically via useOptions()
  },
  {
    key: "tag", // Matches custom filter "tag"
    label: "Tag",
    type: "text" as const,
  },
  // DON'T include "name" - it's in search_fields
],
```

### Form Validation (Critical Updates)

#### Model Constraints Discovery
Check Django models for field constraints:

```python
# Example from models
target = models.TextField(max_length=100, validators=[TargetValidator(Regex.TARGET)])
name = models.TextField(max_length=100, unique=True, validators=[Validator(Regex.NAME, code="name")])
description = models.TextField(max_length=300, validators=[Validator(Regex.TEXT, code="description")])
```

#### Frontend Sync Requirement
Frontend Zod validation MUST exactly match Django constraints:

```typescript
formSchema: z.object({
  target: z.string().min(1).max(100).regex(TARGET_REGEX),
  name: z.string().min(1).max(100).regex(NAME_REGEX),
  description: z.string().max(300).regex(TEXT_REGEX).optional(),
}),
```

#### Validation Sources to Check
1. **Model field definitions**: `max_length`, `validators`, `choices`
2. **Serializer validation rules**: Custom `validate_*` methods
3. **Custom validators**: Like `TargetValidator`, `Regex.NAME`

### New Constants (New Section)

#### Adding a constant for a new entity
When building a page for a new entity with enum fields, define the constant in the appropriate file under `/frontend/app/constants/` (create a new file if the domain doesn't exist yet) and re-export it from `constants/index.ts`:

```typescript
// constants/my-entity.ts
export const myEntityStatuses = [
  { value: "Active", color: "success", icon: "i-lucide-check-circle" },
  { value: "Pending", color: "warning", icon: "i-lucide-clock" },
  { value: "Inactive", color: "neutral", icon: "i-lucide-circle" },
];
```

```typescript
// constants/index.ts — add the re-export
export * from "./my-entity";
```

Then import in pages/components as usual: `import { myEntityStatuses } from "~/constants"`.

### Custom Forms (New Section)

#### Dynamic Fields Example
When form fields change based on other field values:

```typescript
// Example: Target type changes available fields
const createFormFields = computed(() => [
  {
    key: "target_type",
    label: "Target Type",
    type: "select",
    required: true,
    options: targetTypes,
  },
  ...(formData.target_type === "Domain" ? [{
    key: "subdomain_discovery",
    label: "Enable Subdomain Discovery",
    type: "checkbox",
  }] : []),
  ...(formData.target_type === "Network" ? [{
    key: "cidr_range",
    label: "CIDR Range",
    type: "text",
    required: true,
    placeholder: "192.168.1.0/24",
  }] : []),
]);
```

#### Multi-Entity Forms Example
From `/frontend/app/components/reports/form.vue` - forms that combine entities:

```vue
<UFormField
  v-if="!entity"
  name="target"
  label="Target"
  hint="Filter report's findings by target"
>
  <USelectMenu
    v-model="formData.target"
    :items="targetOptions"
    value-key="id"
    label-key="target"
    @update:model-value="onTargetChange"
  />
</UFormField>
<UFormField
  v-if="!entity"
  name="task"
  label="Task"
  hint="Filter report's findings by task"
>
  <USelectMenu
    v-model="formData.task"
    :items="taskOptions"
    value-key="id"
    label-key="label"
    :disabled="taskOptions.length === 0"
  />
</UFormField>
```

#### Custom Form Components Pattern
When standard CrudForm isn't sufficient:

```vue
<!-- Custom form component -->
<template>
  <UForm :state="formData" :validate="validate" @submit="save">
    <!-- Custom field combinations -->
    <div class="grid grid-cols-2 gap-4">
      <UFormField name="port" label="Port">
        <UInput v-model="formData.port" type="number" />
      </UFormField>
      <UFormField name="authentication" label="Authentication">
        <USelectMenu v-model="formData.authentication" :items="authOptions" />
      </UFormField>
    </div>
    <!-- Custom validation logic -->
  </UForm>
</template>
```

## Implementation Checklist

### Before Starting
- [ ] Determine page type: **listing** (`CrudPage` / `FindingsMultiple`), **detail** (`FindingsSingle` / entity detail), or **metrics** (`MetricsIndex` + chart sub-components)
- [ ] For pages under `projects/[project_id]/`, use `useCurrentProject()` to access project state rather than fetching it again
- [ ] Check `/backend/security/authorization/roles.py` for entity permissions
- [ ] Find the FilterSet class to see available filter fields
- [ ] Check model constraints in Django models
- [ ] Verify search_fields in ViewSet to avoid duplicate filters

### Finding Detail Page (`FindingsSingle`)
- [ ] Create page at `pages/projects/[project_id]/[entity_plural]/[entity_id].vue`
- [ ] Add `definePageMeta({ layout: "project" })`
- [ ] Create `api` with `useApi("/api/[endpoint]/")`, `entity` ref, `loading` ref
- [ ] Fetch entity in `onMounted` and set `loading` in `finally`
- [ ] Pass correct `fix-verb`: `"Fix"` for findings, `"Discard"` for assets (with `is-asset`)
- [ ] Use `FindingsMetadataHost/Port/Technology/Vulnerability` for related entity links
- [ ] Embed related finding wrappers in `#custom` slot, gated by `entity.related.length > 0`
- [ ] Add `@update="fetch()"` to refresh after triage/fix
- [ ] For integration-conditional sections, call the relevant `integrations.fetch*` in `onMounted`

### Finding Listing Page (`FindingsMultiple`)
- [ ] Determine if the entity is a finding type → use `FindingsMultiple` wrapper pattern
- [ ] Create component at `components/findings/[type].vue`
- [ ] Create listing page at `pages/projects/[project_id]/[entity_plural]/index.vue`

### Permission Implementation
- [ ] Use correct permission class names (`OwnerPermission`)
- [ ] Map frontend permissions to exact role definitions from roles.py
- [ ] Implement admin || owner pattern for owner-controlled entities
- [ ] Test permission enforcement for each role

### Filter Implementation
- [ ] Only include FilterSet fields that exist in backend
- [ ] Exclude fields that are already in search_fields
- [ ] Import static enum constants from `~/constants`
- [ ] Use `useOptions()` for dynamic options that need API calls
- [ ] If a new enum is needed, add it to the appropriate `constants/` file and re-export from `index.ts`
- [ ] Test all filter combinations

### Form Implementation
- [ ] Match Zod validation to Django model constraints exactly
- [ ] Check both model fields AND serializer validation rules
- [ ] Implement dynamic fields if form logic requires it
- [ ] Test form validation edge cases

### Table Column Implementation
- [ ] Instantiate `const table = useTable()` at the top of `<script setup>`
- [ ] Use `table.valueCell()` for all plain text cells — never write `h("span", { class: "font-medium" }, ...)` manually
- [ ] Use `table.badgeCell()` for status/type badges, `table.usernameCell()` for users
- [ ] Use `table.counterCell()` for counts that link to filtered list pages
- [ ] Use `table.linkCell()` / `table.externalLinkCell()` for navigable cells
- [ ] Use `table.hostCell()`, `table.portCell()`, `table.technologyCell()`, `table.toolCell()` for the respective finding types

### Delete Message Implementation
- [ ] Use `buildDeleteMessage(entityType, entityLabel?, warningTitle?, warningDescription?, verb?)` for all `deleteMessage` fields — never build the array manually
- [ ] Pass a meaningful entity label (e.g. `entity.name`, `entity.target`) as the second arg so users know what they're deleting
- [ ] Use the `verb` and `deleteVerb`/`deleteIcon` config fields together for non-delete actions (e.g. "cancel" for scans)
- [ ] Add a red warning when deletion cascades to related data

### Metrics Page Implementation
- [ ] Use `MetricsIndex` as the hub — never build the tabbed structure from scratch
- [ ] Add new sub-components under `components/metrics/[entity]/`
- [ ] Pair a `FindingsCounterSingle` counter card with charts in entity-specific tabs
- [ ] Use `MetricsChartsBar` or `MetricsChartsHalfDonut` (Unovis) for all charts — never write raw chart code
- [ ] Gate tabs on count > 0 or loading in `tabCountMap` / `tabLoadingMap`

### DefectDojo Integration
- [ ] Use `DefectdojoModal` for project/target-level sync configuration — never build a custom form
- [ ] Use `DefectdojoLink` for linking to a DefectDojo entity — it self-guards on `is_available` and `id`
- [ ] For table columns, spread the column conditionally on `settings?.is_available` and set visibility to `integration?.enabled`
- [ ] Call `integrations.fetchDefectDojo()` in `onMounted` when the component uses either component

### Backend Integration
- [ ] Import constants from `~/constants`, not inline definitions
- [ ] Use `useOptions()` composable for dynamic dropdown options
- [ ] Use auto-imported utils (httpStatusColor, getPortIcon, copyText, formatCount, etc.) directly without imports
- [ ] Test API integration thoroughly

## Testing Checklist

- [ ] Page loads without errors
- [ ] Search functionality works
- [ ] All filters function correctly
- [ ] Pagination works properly
- [ ] Create/edit forms validate correctly
- [ ] Permissions are enforced
- [ ] Backend API integration works
- [ ] Icons and styling are consistent
- [ ] Loading states display properly
- [ ] Error handling works

## Common Issues

### Permission Errors
- Check that backend ViewSet has proper `permission_classes`
- Verify user roles are correctly mapped in frontend
- Ensure Django model permissions exist

### Filter Not Working
- Verify filter key matches Django FilterSet field name
- Check that backend ViewSet includes `filterset_class`
- Confirm filter options data structure is correct

### Form Validation Issues
- Match Zod schema constraints to Django serializer validation
- Verify field names match between frontend and backend
- Check for required field mismatches

### API Integration Problems
- Confirm endpoint URL matches Django URL patterns
- Verify serializer includes all required fields
- Check for CORS issues in development

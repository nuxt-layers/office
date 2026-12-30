# Office — consumer contract

| Item | Status |
|---|---|
| Contract version | `1.0.0-target` — target contract |
| Implementation | None. No package, export, route, component or screen described here exists |
| Release | None |
| Verification | None. No conformance, security, accessibility or performance claim |
| Package distribution | `@nuxt-layers/office` is the intended package. Nothing is published |

**In short:** an optional application composition that gives an organisational group one authorised workspace over its people, work, places, resources, documents, alerts, reports and activity. It works for remote, logical, physical, hybrid and shared-premises offices. It owns no business data and grants no permission.

| It does | It never does |
|---|---|
| Publish a versioned Office definition and validate proposed presets | Keep a second organisation, premises, employment, work or asset record |
| Resolve the presets and contexts a caller may use | Infer access, occupancy, attendance, safety or appointment from a preset |
| Read bounded, source-owned views and show their provenance and freshness | Invent counts, merge sources into a claim of consistency or build a search index |
| Lead the user to the owning operation | Proxy, execute, approve or roll back a source command |
| Turn a settings intent into a Configuration change request | Store, approve or activate a setting itself |

| Outside Office | Owner |
|---|---|
| Groups, membership, standing | Identity; Profile (personal details); Job (position definitions) |
| Authentication, permission decisions | Authentication, Authorisation |
| Effective settings, approvals of changes, revision history | Configuration (with Policy and Workflow where required) |
| Places, operational spaces, reservations | Location, Facility, Booking |
| Equipment and custody; stock | Asset; Inventory |
| Engagements, projects, tasks | Employment, Project, Task |
| Documents and editing; delivered notices; reports; evidence; search | Publisher and Content Editor; Notifications; Reporting; Audit; Search |
| Commercial entitlement, legal and privacy restrictions | Subscription; Legal Compliance, Privacy — enforced by the source owner |
| Placement, branding, shell, provider selection | Host |

The governing design, standards and consumed contracts are named in [RESOURCES.md](RESOURCES.md). "MUST" marks required behaviour. "Source" means the artefact that owns the data or operation; "host" means the composing application.

## Install

```json
"@nuxt-layers/office": "github:nuxt-layers/office#master"
```

| Export | Contents | Runtime |
|---|---|---|
| `.` | `composeOffice`, `OfficeCompositionError`, `officeErrorCatalogue`, `officeSettingDeclarations`, every type below | Server; Node 26 or later; no Nuxt, Nitro or Vue |
| `./contracts` | Types, constants, `officeRelease`, `officeSection`, `resolveOfficeDefinition`, `validateOfficeDefinition`, `projectOfficeConfigurationResult` | Browser and server; no I/O |
| `./server` | `createOfficeDeliveryHandler`, `provideOffice` | Server |
| `./nuxt` | Optional Nuxt layer: components, pages, `useOffice` | Nuxt `^4.7.0` |
| `./messages` | `officeMessages`, `createOfficeMessages(overrides?)` | Browser and server |
| `./i18n/en-GB.json`, `./help/en-GB/<topic>.md`, `./resources.json` | Message and help contribution | Data |
| `./tailwind.css` | Source declaration for the components | Build |
| `./capability` | `capability.json` | Data |

Dependencies: `@nuxt-layers/error-normalisation`, and `zod` for the schema that Configuration's setting declaration requires. Optional peers, needed only for `./nuxt`: `nuxt`, `vue`. Every other provider is passed in by the host; Office imports only public types from it.

Resolve no private path. Importing `.`, `./contracts` or `./messages` starts nothing, registers nothing and reads no environment variable.

### Modes

| Mode | Needs | Offers |
|---|---|---|
| Definition | `./contracts` and Organisation Console's pure definition validation | Resolve and validate the release definition and proposed values. No caller, tenant data, network or storage |
| Protected headless | `composeOffice` with every mandatory port | Everything in *Client and server functions* |
| Protected presentation | Headless plus `./nuxt`, Theme Manager and, optionally, UI | *Screens* |

### Compose

One operation. The complete host wiring, including registration and routes, MUST fit within 50 lines.

```ts
// server/plugins/office.ts
import { composeOffice } from '@nuxt-layers/office'
import { provideOffice } from '@nuxt-layers/office/server'
import { archetypes, configuration, identity, decide, time, assets, publisher } from './providers' // composed public services

export default defineNitroPlugin(async (nitroApp) => {
  const office = await composeOffice({
    installationId: 'installation-1',
    ports: { console: archetypes, configuration, identity, decide, time, sources: { assets, publisher } },
    destinations: { 'asset.register': { route: '/assets' }, 'publisher.document': { route: '/documents' } },
  })
  provideOffice(office, { resolveCaller: (event) => resolveOfficeCaller(event) })
  nitroApp.hooks.hook('close', () => office.close())
})
```

For presentation add `extends: ['@nuxt-layers/office/nuxt']`. Also register `officeSettingDeclarations` in the `catalogue` passed to `composeConfiguration`, and pass `officeRelease.archetype` and `officeSection` to Organisation Console where the host composes it.

```ts
function composeOffice(options: OfficeOptions): Promise<OfficeRuntime>

interface OfficeRuntime {
  service: OfficeService
  result: CompositionResult              // what was bound and what is ready
  close(): Promise<void>                 // stop admitting, cancel or drain reads, discard scoped state
}

class OfficeCompositionError extends Error {
  readonly code: 'office.invalid-definition' | 'office.incompatible-release' | 'office.provider-unavailable'
  readonly findings: readonly OfficeDiagnostic[]
}
```

`composeOffice` is deterministic, installs nothing and grants nothing. It rejects, leaving nothing composed, when the definition is invalid or incompatible, a mandatory port is missing or malformed, a destination is unsafe or duplicated, or a module identifier or route collides. A missing or failing optional source never rejects composition; its module is reported unavailable.

## Settings

Office reads no environment variable and holds no secret. All its settings are Configuration settings, declared in `officeSettingDeclarations` in Configuration's `ConfigurationSettingDeclaration` shape (`owner: 'office'`, `version: 1`).

```ts
const officeSettingDeclarations: readonly ConfigurationSettingDeclaration[]
function projectOfficeConfigurationResult(change: ConfigurationChange): OfficeConfigurationResult   // pure
```

| Key | Value and default | Scope, inheritance | Visibility, risk | Constraint |
|---|---|---|---|---|
| `office.presets` | `PresetCollection`, default `{}` | `group`, `none` | `members`, medium | At most 20 presets; every `groupRef` equals the group that holds the value |
| `office.allowed-modules` | `OfficeModuleId[]`, default all eight | `platform` | `server`, medium | Unique known identifiers. A ceiling on selection; enables and entitles nothing |
| `office.panel-timeout` | integer seconds, default 5 | `platform` | `server`, low | 1–15 |
| `office.page-size` | integer, default 25 | `platform` | `server`, low | 1–100, further capped by each source |
| `office.max-concurrent-reads` | integer, default 6 | `platform` | `server`, low | 1–6, per session |

Every key is `organisational` in sensitivity and none is locked by default; the host may lock or narrow one through Configuration's deployment values.

**Precedence.** Configuration's order applies. `office.presets` never inherits across groups or tenants. A source or host limit stricter than a setting wins. Changed values apply to new reads; an affected context is revalidated as soon as a change takes effect.

**No silent fallback.** A missing preset is not active. An invalid, incompatible or unavailable value refuses the affected operation; Office never substitutes another group, version or default for it. If the platform keys cannot be read, the defaults above do not apply and protected reads are refused with `office.authority-unavailable`.

### Presets

```ts
type OfficeModuleId = 'people' | 'work' | 'spaces' | 'assets' | 'documents' | 'alerts' | 'reports' | 'activity'
type OfficeView = 'dashboard' | OfficeModuleId
type OfficeMode = 'logical' | 'remote' | 'physical' | 'hybrid' | 'shared'
type Id = string          // the owning provider's identifier, passed unchanged
type Instant = string     // RFC 3339 UTC
type Revision = string    // opaque; compare for equality only

interface PresetValues {
  label: string                            // 1–120 characters after trim; no control characters or markup
  groupRef: Id                             // an active standard group of the trusted tenant
  mode: OfficeMode                         // descriptive; proves no tenancy, occupancy or safety
  placeRefs: readonly Id[]                 // Location place IDs, unique, 0–50; physical, hybrid and shared need at least 1
  modules: readonly OfficeModuleId[]       // unique, 0–8, within office.allowed-modules
  defaultView: OfficeView                  // 'dashboard' or a selected module; falls back to 'dashboard'
  enabled: boolean                         // false until an authorised change takes effect
}
type PresetKey = string                    // ^[a-z0-9][a-z0-9-]{0,39}$, stable within its group
type PresetCollection = Readonly<Record<PresetKey, PresetValues>>
interface PresetRef { groupId: Id; presetKey: PresetKey }   // not a business identity
```

Several presets may refer to one group and several groups may refer to one permitted place without sharing access. A cross-tenant move is not supported: withdraw, then create an independently authorised preset. Disabling or withdrawing a preset removes navigation and refuses new Office operations for it; it deletes and revokes nothing at any source.

### Changing a preset

Office never writes. The flow is:

1. `previewOfficePreset` validates the values and references and returns `expected`, Configuration's digest of the whole `office.presets` value.
2. `resolveOfficeSettingIntent` returns a `ConfigurationChangeRequest` with `target: { scope: 'group', groupId }`, `set: { 'office.presets': … }`, that `expected`, the caller's `justification` and `requestId`.
3. The caller submits it to Configuration (`getConfigurationChanges().request` or `POST /api/configuration/changes`). Configuration authorises it, applies any procedure and owns idempotency and history.
4. `projectOfficeConfigurationResult(change)` renders the answer. A pending change leaves the last effective revision in force.

`expected` covers the whole collection, so a concurrent change to another preset of the same group conflicts; preview again and resubmit with a new `requestId`. Retry an unanswered submission only with the identical request.

## Host passes

```ts
interface OfficeOptions {
  installationId: Id                                  // immutable for the installation
  definition?: OfficeDefinition                       // default officeRelease
  ports: OfficePorts
  destinations?: Readonly<Record<string, DestinationBinding>>   // key '<owner>.<destination>'
}

interface DestinationBinding {
  route: string                  // same-site absolute path; no scheme, '//' prefix or '..'
  requiredPermission?: string    // the source's published permission, for hiding navigation only
  resource?: (caller: OfficeCaller, groupId: Id) => Promise<ResourceDescriptor>   // from the source's facts
}

interface OfficeCaller {         // built by the server from verified evidence; never from a request body
  principal: AuthenticatedPrincipal   // Authentication; kind 'guest' is refused
  tenantId: Id                        // verified tenant binding
  correlationId: string
  event?: unknown                     // the host request event, for providers that resolve their caller from it
  signal?: AbortSignal
  assertion: CallerAssertion          // Authorisation's verified caller assertion for this request
  identityAuthority?: Authority       // Identity's, from its composition; without it 'people' is unavailable
}

interface OfficePorts {
  console: ArchetypeValidator                  // mandatory
  configuration: OfficeConfigurationPort       // mandatory
  identity: OfficeIdentityPort                 // mandatory
  decide: Authorisation['decide']              // mandatory
  time: ClockPort                              // mandatory
  evidence?: OfficeEvidencePort                // mandatory where the installation requires accountable custody
  diagnostics?: (record: OfficeDiagnostic) => Promise<void>
  signals?: (signal: OfficeSignal) => Promise<void>
  sources?: OfficeSources
}

interface OfficeConfigurationPort {            // Configuration's published functions
  getConfiguration: typeof getConfiguration
  resolveScopeEffective: typeof resolveScopeEffective
  readScope: ReturnType<typeof getConfigurationChanges>['readScope']
}
interface OfficeIdentityPort {                 // Identity's published functions
  resolveActor: ReturnType<typeof getIdentityDirectory>['resolveActor']
  describeGroup: ReturnType<typeof getIdentityDirectory>['describeGroup']
}
```

A port that throws, times out or returns an invalid value means **unavailable**: the affected operation is refused or the panel marked unavailable, never allowed or filled from elsewhere. The authenticated principal is Authentication's assertion; Office verifies no credential itself.

### Source ports

Each is optional. A module without its required source is `not-installed`.

```ts
interface OfficeSources {
  memberships?: Pick<ReturnType<typeof getIdentityMemberships>, 'list'>          // people; needs caller.identityAuthority
  profile?: { lookupProfileDisplayNames: typeof lookupProfileDisplayNames }      // people: names, purpose 'listing'
  employment?: EmploymentReadFacet<unknown>                                      // people: assignments
  job?: JobReadFacet<unknown>                                                    // people: position titles
  task?: TaskReadFacet<unknown>                                                  // work
  project?: ProjectReadFacet<unknown>                                            // work
  locations?: Pick<LocationService, 'getPlace' | 'listPlaces'>                   // spaces
  facility?: FacilityReadFacet<unknown>                                          // spaces: operational spaces
  booking?: Pick<BookingService, 'searchAvailability'>                           // spaces: availability, filtered by location
  assets?: Pick<AssetService, 'listAssets' | 'getAsset'>                         // assets
  publisher?: { listPublishedDocuments: typeof listPublishedDocuments; siteId: string; types: readonly string[] }  // documents
  notifications?: Pick<V1.Notifications<unknown>, 'getInbox'>                    // alerts: composed with contractVersion 1
  reporting?: Pick<Reporting, 'asCaller'>                                        // reports
  audit?: Pick<Audit<unknown>, 'query'>                                          // activity
  search?: { service: Pick<Search<unknown>, 'query'>
    sources: Partial<Record<OfficeModuleId, readonly string[]>> }                // Search source IDs per module
}
```

The named provider types and functions are those providers' exports. Office maps `OfficeCaller` and the selected scope to each provider's own caller and request types; the host writes no adapter.

### Read facets

Employment, Job, Task, Project and Facility have no published contract for these reads. Their conceptual designs define the following facets; each owner publishes its own, keeps all authority and derives the actor from the trusted event. Until an owner's implementation is accepted, its feature is `not-installed` in operational composition. Test doubles implement the facet as written.

```ts
type ReadCall<E> = { event: E; scope: { installationId: Id; tenantId: Id; groupId: Id }
  correlationId: string; deadline: Instant; signal?: AbortSignal }
type ReadPage<T> =
  | { status: 'verified'; items: readonly T[]; nextCursor?: string; asOf: Instant; revision: Revision
      coverage: 'complete' | 'partial' | 'unknown' }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
type PageInput = { cursor?: string; limit: number /* 1–100 */ }
type ReadItem = { id: string; label: string; status?: string; due?: Instant; permittedActions: readonly string[] }

type AssignmentSummary = ReadItem & { subjectId: Id; positionId?: string; from: string; until?: string }
interface EmploymentReadFacet<E> {                     // permission employment.read
  listAssignments(c: ReadCall<E>, i: PageInput & { subjectIds: readonly Id[] /* 1–100 */ }): Promise<ReadPage<AssignmentSummary>>
}
interface JobReadFacet<E> {                            // job.read
  listPositions(c: ReadCall<E>, i: PageInput & { positionIds: readonly string[] /* 1–100 */ }): Promise<ReadPage<ReadItem>>
}
type WorkFilter = PageInput & { status?: readonly string[]; dueFrom?: Instant; dueTo?: Instant
  sort?: 'due' | 'updated' | 'title'; direction?: 'asc' | 'desc' }
interface TaskReadFacet<E> {                           // tasks:view
  listMyWork(c: ReadCall<E>, i: WorkFilter): Promise<ReadPage<ReadItem>>     // personal
  listTasks(c: ReadCall<E>, i: WorkFilter): Promise<ReadPage<ReadItem>>      // group
}
interface ProjectReadFacet<E> {                        // project:view
  listProjects(c: ReadCall<E>, i: WorkFilter & { mine: boolean }): Promise<ReadPage<ReadItem>>
}
interface FacilityReadFacet<E> {                       // facility.read, facility.restriction.read
  listSpaces(c: ReadCall<E>, i: PageInput & { placeRefs: readonly Id[] /* 1–50 */ }): Promise<ReadPage<ReadItem & { placeRef: Id }>>
  listRestrictions(c: ReadCall<E>, i: PageInput & { placeRefs: readonly Id[] /* 1–50 */ }): Promise<ReadPage<ReadItem & { placeRef: Id }>>
}
```

`ReadItem` maps to `OfficeItem` as `id` → `ref`, `due` → `deadline`, `permittedActions` → `actions`. The `deadline` filter and sort keys of Office map to `due`, `label` to `title`. `refused` is `denied`; `unavailable` and `unknown` are never empty.

### Definition validation

Organisation Console has no published contract; its conceptual design defines the validator and contribution.

```ts
type ArchetypeValidator = {
  validateDefinition(input: { definition: unknown; contracts: readonly { provider: string; interface: string; version: string }[] }):
    | { ok: true; definition: OfficeArchetype }
    | { ok: false; diagnostics: readonly { field?: string; code: string }[] }
}
```

The host includes `{ definitions: [officeRelease.archetype], sections: [officeSection] }` among the selected releases of `composeOrganisationConsole` where it composes the Console.

### Evidence, diagnostics and signals

```ts
interface OfficeEvidencePort {
  required: boolean
  record(input: OfficeEvidence, signal: AbortSignal): Promise<{ accepted: boolean; receipt?: string }>
}
interface OfficeEvidence {
  action: 'office.context.access' | 'office.context.denied' | 'office.definition.selected' | 'office.binding.changed'
  actor: { principalId: Id; kind: 'person' | 'service' } | 'unknown'
  installationId: Id; tenantId?: Id; groupId?: Id
  resource: { type: 'office.preset' | 'office.definition' | 'office.binding'; id: string }
  occurredAt: Instant
  outcome: 'allowed' | 'denied' | 'selected' | 'changed'
  correlationId: string
  assurance?: string
  revision?: Revision
}
```

The host maps `OfficeEvidence` to Audit's evidence intake under source `office` and registers those four actions. When `required` is true and custody is not accepted, the protected disclosure or action is refused with `office.authority-unavailable`. A receipt is evidence custody, not success at any source. Ordinary refresh and navigation are not recorded. Configuration and sources record their own changes and actions; Office does not duplicate them.

```ts
interface OfficeDiagnostic {
  code: 'office.definition.invalid' | 'office.binding.unavailable' | 'office.panel.timeout' | 'office.panel.failed'
      | 'office.context.invalidated' | 'office.request.throttled' | 'office.internal.failure'
  severity: 'info' | 'warning' | 'error'
  module?: OfficeModuleId; provider?: string
  outcome?: string; correlationId?: string; elapsedMs?: number; release: string
}
interface OfficeSignal { name: 'office.composition.duration' | 'office.panel.duration' | 'office.panel.outcome' | 'office.request.throttled'
  value: number; unit: 'ms' | 'count'; module?: OfficeModuleId; outcome?: string }
```

Neither carries labels, query text, contact details, identifiers of another scope, secrets or raw causes. A failing diagnostic or signal sink changes no result and is not logged recursively.

## Client and server functions

### Definition

```ts
interface OfficeArchetype {                  // conforms to Organisation Console's ArchetypeDefinition design
  id: 'office'; version: string; schemaVersion: 1; digest: string
  source: '@nuxt-layers/office'
  labelKey: string; descriptionKey: string
  visibility: 'public'
  applicableKinds: readonly ['standard']
  compatibleContracts: readonly { provider: string; interface: string; version: string }[]
  fields: readonly ArchetypeField[]          // label, mode, placeRefs, modules, defaultView
  positionTypes: readonly []; relationshipTypes: readonly []; suggestions: readonly []
  retired: boolean
}
interface ArchetypeField {
  key: 'label' | 'mode' | 'placeRefs' | 'modules' | 'defaultView'
  labelKey: string; kind: 'string' | 'enum' | 'reference'; list: boolean; required: boolean
  default?: unknown; allowedValues?: readonly string[]; min?: number; max?: number
  overridable: boolean; referenceKind?: 'location.place'
}
interface ModuleDescriptor {
  id: OfficeModuleId
  labelKey: string; helpKey: string
  sources: readonly { port: keyof OfficeSources; provider: string; required: boolean; feature: string }[]
  destinations: readonly string[]            // '<owner>.<destination>' identifiers the module may offer
  filters: readonly ('personal' | 'status' | 'from' | 'to')[]
  sorts: readonly ('deadline' | 'label' | 'updated')[]
}
interface OfficeDefinition {
  id: 'office'; version: string; schemaVersion: 1; digest: string
  archetype: OfficeArchetype                 // what Organisation Console validates
  modules: readonly ModuleDescriptor[]       // Office-owned; 0–8, unique
  defaults: Pick<PresetValues, 'mode' | 'placeRefs' | 'modules' | 'defaultView' | 'enabled'>
}

const officeRelease: OfficeDefinition        // defaults: 'remote', [], [], 'dashboard', false
const officeSection: ConsoleSection          // the navigation contribution
interface ConsoleSection {
  id: 'office'; labelKey: string; descriptionKey: string; order: number; iconKey?: string
  requiredInterfaces: readonly string[]; accessRequirement: 'office-context'
  destination: '/office'; actions: readonly []
}

function resolveOfficeDefinition(version?: string): OfficeResult<OfficeDefinition>
function validateOfficeDefinition(input: { definition: unknown; values?: unknown }, validator: ArchetypeValidator):
  { valid: boolean; diagnostics: readonly OfficeDiagnosticField[] }          // synchronous and pure
interface OfficeDiagnosticField { field?: string; code: string }
```

`digest` is the lower-case hex SHA-256 of the definition's canonical JSON without `digest`. A definition is data: it holds no executable code, URL to fetch or provider pointer. An unknown release, unknown field or unsupported `schemaVersion` is refused; no other version is substituted.

### Module table

| Module | Shows | Required source | Optional sources | Destinations (owner) |
|---|---|---|---|---|
| `people` | Members the caller may see, with permitted names | `memberships` | `profile`, `employment`, `job` | directory, membership, engagement |
| `work` | Own and permitted group items, due dates and status | `task` or `project` | the other; a selected approval destination | task, project, approval |
| `spaces` | Selected places and spaces, restrictions, confirmed availability | `locations` | `facility`, `booking` | place, facility, booking |
| `assets` | Equipment and custody status | `assets` | — | register, asset, handover |
| `documents` | Current published documents and notices | `publisher` | — | document, editor |
| `alerts` | Unread and action-required notices | `notifications` | — | inbox, preferences |
| `reports` | Report definitions and their destinations | `reporting` | — | report, export |
| `activity` | Action, outcome, time and target of evidence the caller may query; actor detail stays in Audit | `audit` | — | evidence |

Each card shows only what its source returned for this caller. Where only a destination is bound, the card offers it without metrics. `reports` lists definitions; running and exporting happen in Reporting. Activity is what Audit discloses, not proof of all activity. Stock is an Inventory destination, never an Office record.

### Service

```ts
type OfficeResult<T> = { ok: true; value: T } | { ok: false; error: OfficeError }

interface OfficeContext {                    // a disposable view, never a credential
  presetRef: PresetRef; installationId: Id; tenantId: Id; groupId: Id
  effectiveRevision: Revision; definitionVersion: string
  label: string; mode: OfficeMode
  placeRefs: readonly Id[]                   // those the caller may see
  moduleIds: readonly OfficeModuleId[]       // selected, allowed, bound and permitted
  defaultView: OfficeView
  asOf: Instant
}
interface ContextRef { presetRef: PresetRef; effectiveRevision: Revision }

type PanelState = 'current' | 'stale' | 'partial' | 'unavailable' | 'denied' | 'empty' | 'unknown'
interface OfficeItem { ref: string; label: string; status?: string; deadline?: Instant; actions: readonly string[] }
interface SourceProjection {
  module: OfficeModuleId; owner: string; resourceType: string
  items: readonly OfficeItem[]
  count?: number; nextCursor?: string; revision?: string
  asOf: Instant
  coverage: 'complete' | 'partial' | 'unknown'
  state: PanelState
  error?: OfficeError
  destination?: NavigationIntent
}
interface OfficeDashboardView {
  context: OfficeContext
  panels: readonly SourceProjection[]
  actions: readonly AvailableOfficeAction[]
  completeness: 'complete' | 'partial'
  generatedAt: Instant
  generation: number
}
interface ViewRequest {
  context: ContextRef; module: OfficeModuleId
  filters?: { personal?: boolean; status?: readonly string[]; from?: Instant; to?: Instant }   // personal defaults to true for work
  sort?: { by: 'deadline' | 'label' | 'updated'; direction: 'asc' | 'desc' }
  cursor?: string; pageSize?: number
  generation: number                         // chosen by the caller and echoed
}
interface NavigationIntent {
  owner: string; destination: string
  params: Readonly<Record<string, string>>   // opaque identifiers only
  returnTo?: { view: OfficeView; presetRef: PresetRef }
}
interface AvailableOfficeAction {            // not a grant or execution token
  owner: string; action: string; target: string
  navigation: NavigationIntent
  assuranceHint?: 'aal2' | 'phishing-resistant'
}
interface OfficeSettingsView {
  presetRef?: PresetRef; values?: PresetValues; effectiveRevision?: Revision
  presetKeys: readonly PresetKey[]
  defaults: OfficeDefinition['defaults']
  allowedModules: readonly OfficeModuleId[]
  pending: readonly OfficeConfigurationResult[]
  history?: NavigationIntent
  canChange: boolean                         // advisory; Configuration decides
}
interface OfficePreview {
  valid: boolean
  diagnostics: readonly OfficeDiagnosticField[]
  modules: readonly ModuleReadiness[]
  expected: string | null                    // digest of office.presets; null if the group has none
  pendingChanges: boolean
}
type OfficeSettingIntent =
  | { kind: 'create' | 'revise'; presetKey: PresetKey; values: PresetValues }
  | { kind: 'enable' | 'disable' | 'withdraw'; presetKey: PresetKey }
interface OfficeConfigurationResult {
  changeId: Id
  status: 'pending' | 'applied' | 'rejected' | 'cancelled' | 'expired' | 'conflicted'
  blockedBy: readonly string[]
  effectiveFrom?: Instant
  reasonCode?: string
}
interface SearchView {
  items: readonly (OfficeItem & { owner: string })[]
  nextCursor?: string; completeness: 'complete' | 'partial' | 'unknown'; asOf: Instant; generation: number
}
interface ModuleReadiness {
  module: OfficeModuleId
  state: 'ready' | 'degraded' | 'not-configured' | 'not-installed' | 'not-operational' | 'unknown'
  missing: readonly (keyof OfficeSources)[]
}
interface CompositionResult {
  definitionVersion: string
  core: 'ready' | 'unavailable'
  modules: readonly ModuleReadiness[]
  destinations: readonly string[]
  diagnostics: readonly OfficeDiagnostic[]
}
interface OfficePage<T> { items: readonly T[]; nextCursor?: string; completeness: 'complete' | 'partial' }

interface OfficeService {
  listOfficeContexts(caller: OfficeCaller, input: { groupId?: Id; cursor?: string; limit?: number }): Promise<OfficeResult<OfficePage<OfficeContext>>>
  resolveOfficeContext(caller: OfficeCaller, input: { presetRef: PresetRef; expectedRevision?: Revision }): Promise<OfficeResult<OfficeContext>>
  previewOfficePreset(caller: OfficeCaller, input: { presetRef: PresetRef; values: PresetValues }): Promise<OfficeResult<OfficePreview>>
  getOfficeSettings(caller: OfficeCaller, input: { groupId: Id; presetKey?: PresetKey }): Promise<OfficeResult<OfficeSettingsView>>
  resolveOfficeSettingIntent(caller: OfficeCaller, input: { groupId: Id; intent: OfficeSettingIntent; expected: string | null
    requestId: string; justification: { reasonCode: string; reference?: string } }): Promise<OfficeResult<ConfigurationChangeRequest>>
  getOfficeDashboard(caller: OfficeCaller, input: { context: ContextRef; modules?: readonly OfficeModuleId[]; generation: number }): Promise<OfficeResult<OfficeDashboardView>>
  getOfficeModule(caller: OfficeCaller, request: ViewRequest): Promise<OfficeResult<readonly SourceProjection[]>>
  refreshOfficeView(caller: OfficeCaller, request: ViewRequest): Promise<OfficeResult<readonly SourceProjection[]>>
  searchOffice(caller: OfficeCaller, input: { context: ContextRef; text: string /* 1–256 */; modules?: readonly OfficeModuleId[]
    cursor?: string; pageSize?: number; generation: number }): Promise<OfficeResult<SearchView>>
  resolveOfficeAction(caller: OfficeCaller, input: { context: ContextRef; owner: string; action: string; target: string
    sourceRevision?: string }): Promise<OfficeResult<AvailableOfficeAction>>
  resolveOfficePresentation(caller: OfficeCaller, input: { placement: 'dashboard' | 'settings'; presetRef?: PresetRef }): Promise<OfficeResult<readonly NavigationIntent[]>>
  describeOfficeReadiness(): CompositionResult
  describeOfficeResources(): OfficeResources
}
```

`resolveOfficeDefinition` and `validateOfficeDefinition` are the pure functions above. `describeOfficeReadiness` returns no customer data; it does not authorise its caller, so the host MUST restrict it to installation operators.

### Behaviour

**Context resolution**, in order; the first failure ends the operation:

1. The caller is a person or service with an unexpired principal of this installation and `standing: 'allowed'`.
2. Identity shows the preset's group as an active standard group of `caller.tenantId`.
3. Configuration returns `office.presets` effective for that group with `atomicRequired: true`; Configuration decides whether this caller may read it.
4. The preset exists and `enabled` is true.
5. `expectedRevision`, or `context.effectiveRevision`, equals the effective revision.
6. Modules are intersected with `office.allowed-modules`, bound sources and current permission.

Every protected operation repeats these steps; nothing a client holds is evidence of access. `listOfficeContexts` considers only groups the caller belongs to or names, and discloses no refused preset, label or count. `getOfficeSettings`, `previewOfficePreset` and `resolveOfficeSettingIntent` do not require step 4, and need Configuration's read and, to change, its setting-change permission.

**Panels** are read independently. One source's failure never fails the dashboard: its panel carries `unavailable` and `completeness` becomes `partial`. `empty` and a `count` of 0 require complete authorised coverage. A module the caller may not know about is omitted entirely; `denied` appears only where its existence is already disclosed. `stale` data is shown only after current authority is rechecked.

**Cursors** are opaque, at most 2 KiB, and bound to caller, preset, revision, module, filters and sort. Any mismatch is `office.invalid-query`.

**Limits.** At most 8 modules and 50 places per preset; 25 items per panel by default and 100 at most; at most `office.max-concurrent-reads` source reads and 2 outstanding refreshes per session, identical refreshes coalesced; further requests are `office.throttled` with `retryAfterSeconds`. Unbounded fan-out, prefetch and cross-source joins are prohibited. Limits are enforced per instance; Office has no shared session store.

**Deadlines and retry.** Each source read is cancelled after `office.panel-timeout`. A transient read is retried at most once within that deadline, with jitter and only while the scope is still valid. Office retries no mutation. An aborted `caller.signal` yields `office.cancelled` and cancels disposable reads only.

**Source actions.** Office resolves a destination; the source authorises, validates, enforces procedures and commits, identically when called directly. Office shows accepted, pending, completed, rejected, failed, cancelled and uncertain as the source distinguishes them. After an unanswered submission, check the source's status or repeat its idempotent request; never assume success.

**Lifecycle.** On context change, sign-out, expiry, revocation, reload or a restored tab, discard reads, forms, cursors and results, and reauthorise. Reject a late response whose context, revision or `generation` differs. Warn before a voluntary switch with unsaved edits; a forced revocation discards them. There is no durable state, job, event, outbox, cache shared between callers or browser storage of protected data. Source or host invalidation signals cause a fresh read and confer no access; no polling is required. Restart regenerates everything.

**Time.** Freshness uses `ports.time`. An unavailable time cannot establish current authority or safety. Deadlines and time zones are the source's; show the user's zone and the original where material.

**Performance target**, excluding none of the above: 50 concurrent sessions, 8 modules, source test reads within 500 ms, 25 items per panel — Office processing p95 ≤ 100 ms, permitted skeleton p95 ≤ 1 s, healthy panels p95 ≤ 3 s, timeout state by the deadline plus 1 s.

### Errors

```ts
type OfficeErrorCategory = 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict'
  | 'throttled' | 'unavailable' | 'internal' | 'unclassified'
interface OfficeError {
  code: string                    // an office.* code below, or a preserved source code
  source: string                  // 'office' or the source's catalogue source
  category: OfficeErrorCategory
  messageKey: string
  retry: 'yes' | 'no' | 'conditional' | 'unknown'
  correlationId: string
  field?: string                  // approved field name only
  retryAfterSeconds?: number
}
const officeErrorCatalogue: Catalogue    // Error Normalisation: source 'office', schema 1
```

The message key equals the code. Delivery status is the handler's mapping.

| Code | Category | Meaning | Retry | Status |
|---|---|---|---|---|
| `office.invalid-definition` | invalid | Invalid, untrusted or unsupported declaration | no, until corrected | 422 |
| `office.incompatible-release` | conflict | Incompatible version or binding | conditional | 409 |
| `office.invalid-preset` | invalid | Invalid values or constraints | no, until corrected | 422 |
| `office.invalid-query` | invalid | Invalid filter, cursor, page or intent | no, until corrected | 400 |
| `office.unauthenticated` | unauthenticated | No valid caller | conditional, after sign-in | 401 |
| `office.context-denied` | forbidden | Unpermitted or unknown protected context | no, until authority changes | 403 |
| `office.context-missing` | not_found | No eligible context; indistinguishable from denied where required | conditional | 404 |
| `office.context-changed` | conflict | Stale revision or revoked context | conditional, select again | 409 |
| `office.reference-unavailable` | unavailable | A required reference is missing, restricted or unverified | conditional | 503 |
| `office.module-disabled` | conflict | Functionality not enabled | conditional | 409 |
| `office.provider-unavailable` | unavailable | Binding missing or degraded, or read failed | conditional | 503 |
| `office.authority-unavailable` | unavailable | Mandatory access, constraint or evidence result unknown | conditional | 503 |
| `office.timeout` | unavailable | Read deadline exceeded | conditional, reads only | 503 |
| `office.throttled` | throttled | Admission bound reached | conditional | 429 |
| `office.navigation-invalid` | forbidden | Destination invalid or not permitted | no, until corrected | 403 |
| `office.internal` | internal | Unexpected local failure | conditional, reads only | 500 |
| `office.cancelled` | conflict | Disposable read cancelled | conditional | 409 |

Validated source errors keep their code and meaning. A malformed or unknown one is projected as `unclassified`; raw causes are never traversed or disclosed.

### Delivery handler

```ts
function createOfficeDeliveryHandler(office: OfficeRuntime, options: {
  resolveCaller(event: unknown): Promise<OfficeCaller | null>
}): (request: Request, event?: unknown) => Promise<Response>
function provideOffice(office: OfficeRuntime, options: { resolveCaller(event: unknown): Promise<OfficeCaller | null> }): void
```

With `./nuxt`, the layer mounts this handler at `/api/office/delivery` for its own components. It is **private transport, not an Office API**: it accepts only the typed read and intent operations of `OfficeService` for the session's own caller, takes no caller or tenant from the body, requires an allowed origin and anti-forgery protection, answers `Cache-Control: no-store`, forwards to nothing else and executes no command. Its paths and bodies may change with any release; other consumers use `OfficeService`.

### Resources

```ts
interface OfficeResources {
  help: {                                     // Help's resource contribution envelope, also in package.json 'resources'
    type: 'native-help'; namespace: 'office'; schemaVersion: 1
    release: string; location: './help/'; locales: readonly string[]; access: 'public' | 'protected'
  }
  messages: { namespace: 'office'; release: string; location: './i18n/'; locales: readonly string[] }
}
const officeMessages: Readonly<Record<string, string>>
function createOfficeMessages(overrides?: Readonly<Record<string, string>>):
  (key: string, params?: Readonly<Record<string, string | number>>) => string
```

Help topics: `context`, `dashboard`, `modules`, `search`, `actions` and `errors` for permitted users; `settings` and `lifecycle` for setting administrators; `operations` for operators. Restricted content never enters a public bundle. Message families under `office.`: `context`, `dashboard`, `module`, `search`, `settings`, `confirm`, `state`, `action`, `operations`, and every error code. Parameters are limited to approved module and field labels, bounded counts, dates, revisions and retry durations. `en-GB` is required and is the fallback; an override changes wording, never meaning, security or accessibility.

## Permissions

Office declares **no permission, role, grant or policy** of its own.

| Operation | Needs |
|---|---|
| Definition functions | Nothing |
| `listOfficeContexts`, `resolveOfficeContext`, `resolveOfficePresentation` | Active standing and Configuration's read of the group setting |
| `previewOfficePreset`, `getOfficeSettings` | Configuration read; `configuration.settings:view` for digests and pending changes; permitted reference checks |
| `resolveOfficeSettingIntent` | Configuration `configuration.group-settings:manage`; Configuration checks again on submission |
| Dashboard, module, search and action operations | The context above, plus each source's own permission for every read and action |
| `describeOfficeReadiness` | Host restriction to installation operators |

`decide(caller.assertion, requiredPermission, await resource(…))` is used only to hide destinations; a destination with `requiredPermission` but no `resource`, or any non-allow answer, is hidden. The source decides again. Membership, title, hierarchy, tenant parentage, booking, asset possession, subscription and platform administration imply nothing. Delegated authority is whatever Authorisation currently decides. Unknown, expired or revoked state fails closed. Sources require any step-up, including phishing-resistant authentication, at their own boundary. There is no cross-tenant view or bulk action.

## Screens

Optional. Off unless `./nuxt` is extended. The host supplies Theme Manager, shell, placement and the global help entry.

```ts
<OfficeContextSelector v-model="presetRef: PresetRef | null" :group-id="Id | undefined" />
<OfficeDashboard :preset-ref="PresetRef" />          // emits 'context-change'(PresetRef | null), 'navigate'(NavigationIntent)
<OfficeSettings :group-id="Id" :preset-key="PresetKey | undefined" />   // emits 'submitted'(OfficeConfigurationResult)
<OfficeReadiness :inspect="() => Promise<CompositionResult>" />         // host-protected transport
// all accept :locale (BCP 47), :time-zone, :messages
function useOffice(): Omit<OfficeService, 'describeOfficeReadiness' | 'describeOfficeResources'>   // no caller argument
```

`OfficeDashboard` has one slot per module, `#module-<id>="{ projection }"`, for an owner's published component; the default is a card. `OfficeSettings` submits the change request to Configuration, not to Office.

`nuxt.config.ts`: `office.pages.enabled` (default `true`), `office.pages.paths.dashboard` (`/office`), `office.pages.paths.settings` (`/office/settings`), `office.presentation` (default `true`).

| Screen | Content and interaction |
|---|---|
| Context selector | Permitted presets with group and place context; current selection; explicit no-eligible-context state; confirm a switch with unsaved changes |
| Dashboard | Context, mode and freshness first; then own work and time-sensitive exceptions; then module cards, each with a heading, source, status text, one primary destination and contextual secondary actions; refresh and retry |
| Search | Present only with `search`: query, source filter, results with owner, coverage, paging, no-result and error states |
| Settings | Grouped fields for every preset value; inline validation; change summary; effective versus proposed revision; pending approval; one primary submit; confirm disable and withdraw, stating that records are kept |
| Readiness | Core and module readiness, release, safe provider class and reason; no customer data |

| State | Behaviour |
|---|---|
| Loading | Labelled skeletons; no invented counts |
| Empty, partial, stale, unavailable, unknown | Each distinct and textual; unknown is never zero |
| Denied or context changed | Clear content at once; nothing kept in the browser |
| Pending or uncertain change | Shown as such with a route to the owner's status; never as success |

Navigation shows Office only with an effective permitted context, or permission to configure one; direct routes check the same. Two or three card columns as the container allows, one on narrow screens, with every action still reachable; no horizontal page scrolling from 320 to 1920 CSS pixels. WCAG 2.2 AA: keyboard order, visible focus, dialog focus containment, field-associated errors, restrained live announcements, 44 × 44 px targets, reduced motion, zoom, right-to-left, light, dark and high contrast. Colour never carries authority or completion. No auto-refresh moves focus. Use Theme Manager's semantic roles; no second palette and no hard-coded copy.

## Headless surface

`OfficeService`, `./contracts`, the message keys and the help contribution are sufficient for a replacement interface. It MUST call `OfficeService` from a server boundary with the caller taken from its own session; submit setting changes to Configuration; keep the state, lifecycle and disclosure rules above; and hold no protected data in persistent or shared storage.

The host MUST select compatible providers; build `OfficeCaller` only from verified evidence and the verified tenant binding; declare truthful destinations; register the setting declarations; feed `describeOfficeReadiness` into its health reporting (readiness is not permission); and call `close()` on shutdown.

## You will hit this

- Nothing is active until a preset is effective with `enabled: true`.
- Protected composition needs an accepted implementation of Organisation Console's definition validation.
- `work`, assignment detail and operational spaces stay `not-installed` until their owners implement the read facets.
- A remote or logical Office needs no place, Location or Facility.
- A booking or a selected place proves neither safe access nor attendance.
- A setting conflict may come from another preset of the same group.
- A panel timeout says nothing about whether a source command happened.

### Contracts consumed

"Design" means the provider has no published contract for the interaction, so its conceptual design governs and the signature is given above.

| Provider and interface | Exchange; information owner | Failure and lifecycle | Basis |
|---|---|---|---|
| Organisation Console `archetype-definition`, `archetype-composition` | Office archetype and section → validation and contribution; Console owns the schema | Mandatory; fail closed | Design |
| Configuration 2 `setting-declaration`, `effective-settings`, `setting-change`, `revision` | Declarations, effective values, change requests; Configuration | Mandatory; unavailable refuses | Contract |
| Identity 1 directory, membership list | Actor, group, members with `Authority`; Identity | Mandatory core; fail closed | Contract |
| Authentication 1 `authentication-assertion` | `AuthenticatedPrincipal`; Authentication. The tenant comes from the host's verified binding | Mandatory | Contract |
| Authorisation 5 `access-decision` | `CallerAssertion`, permission, `ResourceDescriptor` → decision | Mandatory; only explicit allow | Contract |
| Error Normalisation 1 `normalise-error` | Catalogue and code → safe projection | Always; generic fallback | Contract |
| Clock 1 `current-time`, `temporal-formatting` | UTC instant | Protected modes | Contract |
| Theme Manager, UI | `presentation.css` and semantic classes; shared controls. Office calls no Theme Manager server interface | Presentation only; the bundled default theme applies | Contract |
| Profile 2 `lookupProfileDisplayNames` | Member IDs and group, purpose `listing` → permitted names | Names omitted | Contract |
| Employment `composition-read` | Assignments of listed members | Detail omitted | Design |
| Job `composition-read` | Position titles | Detail omitted | Design |
| Task, Project `composition-read` | Own and group work | Not installed, or panel unavailable | Design |
| Facility `composition-read` | Spaces and restrictions of selected places | No space or safety claim | Design |
| Location 1 `getPlace`, `listPlaces` | Place references → qualified places | Unresolved selected place refused | Contract |
| Booking 1 `searchAvailability` | Range and `location` → advisory availability of offerings | No availability shown | Contract |
| Asset 1 `listAssets`, `getAsset` | Filtered assets | Panel unavailable | Contract |
| Publisher 2 `listPublishedDocuments` | Documents by site, type and owning group | Panel unavailable | Contract |
| Notifications 1 `getInbox` | Caller's inbox, target surface | Panel unavailable | Contract |
| Reporting 1 `listDefinitions` | Permitted definitions | Panel unavailable | Contract |
| Audit 1 `query`, evidence intake | Evidence summaries; host evidence | Intake may be mandatory | Contract |
| Search 1 `query` | Text, group scope and the host-listed source IDs → results | Exact queries and links remain | Contract |
| Logging, Observability | The `diagnostics` and `signals` callbacks, mapped by the host | Best effort | Contract |
| Privacy, Legal Compliance, Policy, Subscription, Workflow | Restrictions, rules, entitlement, approvals | Enforced by the owner or host; a missing mandatory result refuses; no direct Office call | Contract |
| Help, Localisation | Office's help and messages, contributed through the host | Missing help weakens nothing | Contract |

No source depends on Office, so no initialisation cycle arises.

### Privacy and security

Apply OWASP ASVS 5.0.0 level 2 and the applicable level 3 requirements. Treat every submitted string, reference, provider value, URL and contribution as untrusted: validate, escape labels, permit no executable definition, open redirect, remote fetch or unapproved HTML. Minimise personal data; store none. Never disclose a restricted panel, group label or existence through a deep link, restored tab, direct call, count, facet, export, error, cache or assistive metadata. Retention, export, erasure, rights requests and holds belong to the information's owner. No Office credential or connector exists.

### Contract-conformant test doubles

A double of `OfficeService`, a port or a source MUST:

- use the types, codes, categories and states above exactly;
- apply context resolution order, limits, cursor binding, deadlines and lifecycle;
- reproduce unauthenticated, denied, concealed, missing, changed, throttled, timed out, cancelled, unavailable, partial, pending, conflicting and uncertain results;
- isolate tenants and groups and deny by default;
- script source failure, revocation and late responses, and let tests control time; and
- be selected only by explicit test configuration and be refused in operational configuration. A double is never an authentication or authorisation bypass and never acceptance evidence for a real provider.

`./contracts` types, `officeRelease` and `officeErrorCatalogue` are enough to double `OfficeService`; no Office implementation is needed.

### Compatibility and versioning

Removing or renaming an export, member, code, message key, setting key, module identifier or state; narrowing accepted input; changing order, limits or meaning; or widening disclosure by default is breaking and needs a new contract version. Additions need compatibility review; consumers treat an unknown code or state as unknown. The definition version follows the package release, and `schemaVersion` changes only incompatibly. A retired definition version is never silently replaced: preview the new one, then change the preset through Configuration. Deprecations are announced in the changelog before removal. There is no earlier Office release, data or interface to migrate from.

### Acceptance

An implementation conforms only when evidence shows: each mode, with presentation enabled and absent; every preset field, scope, reference and revision rule; remote without a place, physical and shared with one, several presets, disable, withdraw and re-enable; every module with its source present, absent and incompatible; empty, denied and unknown kept apart; each error row; revocation, late response and tenant isolation without leakage through metadata, cursors, logs, counts or routes; pending, conflicting and approved setting changes; evidence required and unavailable; the limits and performance target; restart; every screen state at 320, 390, 768, 1024, 1440 and 1920 px with keyboard, assistive technology, right-to-left, light, dark and high contrast, and owner visual approval; composition within 50 lines in `examples/minimal-host`; and consumption by an independent host from this document alone. Operational acceptance uses real providers; fixtures do not replace them.

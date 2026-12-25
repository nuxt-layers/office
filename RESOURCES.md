# Resources

The external documents Office relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Architecture hierarchy | Document authority | [README.md](https://github.com/nuxt-layers/architecture/blob/master/README.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Conceptual design | Purpose, behaviour, boundaries and acceptance conditions | [compositions-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/compositions/office/compositions-record.md) |
| Conceptual descriptor | Declared relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/compositions/office/artefact.json) |
| Organisation Console design | Definition dialect, validation and section contribution | [compositions-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/compositions/organisation-console/compositions-record.md) |
| Employment design | Composition read facet | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/employment/capability-record.md) |
| Job design | Composition read facet | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/job/capability-record.md) |
| Task design | Composition read facet | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/task/capability-record.md) |
| Project design | Composition read facet | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/project/capability-record.md) |
| Facility design | Composition read facet | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/facility/capability-record.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Responsibility boundaries | Ownership between artefacts | [responsibility-boundaries.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/responsibility-boundaries.md) |
| Application composition | Host assembly | [application-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/application-composition.md) |
| Installation Architecture | Trust boundary and provisioning | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| Information architecture | Common information and contract semantics | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| Capability Standard | Contracts, manifest and repository | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Contributions and resource envelope | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering Standard | Source layout and test specification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| TypeScript Package Standard | Exports and dependencies | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Nuxt Layer Standard | The optional Nuxt contribution | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| Security Standard | Security baseline | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy Standard | Data protection | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Identity and Access Standard | Callers, scope and authority | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Presentation Standard | Screens and resources | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| ADR-0001 | Composition and modular monolith | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0004 | Conceptual design and contract separation | [ADR-0004-documentation-placement.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0004-documentation-placement.md) |
| ADR-0008 | Compatibility and delivery | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless core and optional presentation | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Composition and acyclic dependencies | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0018 | Policy and required procedures | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework independence | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0022 | Cohesive ownership and information exchange | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Infrastructure

Normative. Office requires no infrastructure of its own; providers' resources follow these.

| Entry | Governs | Verified reference |
|---|---|---|
| Infrastructure contract | Connection and acceptance boundary | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Consumed contracts

Normative for the interaction named in CONTRACT.md. A published contract is not evidence of an available or accepted provider. Organisation Console and Content Editor had published none; where a contract does not cover the interaction, the design row above governs.

| Entry | Relied on for | Verified reference |
|---|---|---|
| Configuration contract | Setting declaration, effective settings and change requests | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Identity contract | Actor, group and membership queries | [CONTRACT.md](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) |
| Authentication contract | `AuthenticatedPrincipal` | [CONTRACT.md](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) |
| Authorisation contract | Access decision | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Error Normalisation contract | Catalogue and safe projection | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Clock contract | Current time and formatting | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| Theme Manager contract | Effective theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI contract | Shared components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Profile contract | Display names | [CONTRACT.md](https://github.com/nuxt-layers/profile/blob/master/CONTRACT.md) |
| Employment contract | Published facets only; reads follow the design | [CONTRACT.md](https://github.com/nuxt-layers/employment/blob/master/CONTRACT.md) |
| Job contract | Published facets only; reads follow the design | [CONTRACT.md](https://github.com/nuxt-layers/job/blob/master/CONTRACT.md) |
| Task contract | Published facets only; reads follow the design | [CONTRACT.md](https://github.com/nuxt-layers/task/blob/master/CONTRACT.md) |
| Project contract | Published facets only; reads follow the design | [CONTRACT.md](https://github.com/nuxt-layers/project/blob/master/CONTRACT.md) |
| Location contract | Place queries | [CONTRACT.md](https://github.com/nuxt-layers/location/blob/master/CONTRACT.md) |
| Facility contract | Published facets only; reads follow the design | [CONTRACT.md](https://github.com/nuxt-layers/facility/blob/master/CONTRACT.md) |
| Booking contract | Availability query | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| Asset contract | Asset queries | [CONTRACT.md](https://github.com/nuxt-layers/asset/blob/master/CONTRACT.md) |
| Publisher contract | Published document listing | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| Notifications contract | Inbox | [CONTRACT.md](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) |
| Reporting contract | Report definitions | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Audit contract | Evidence query and intake | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Search contract | Search query | [CONTRACT.md](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) |
| Logging contract | Diagnostic intake | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Observability contract | Signal intake | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| Help contract | Resource contribution envelope | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |
| Localisation contract | Message contribution boundary | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |
| Privacy contract | Source-enforced restrictions | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance contract | Source-enforced constraints and holds | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Policy contract | Source-enforced rules | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) |
| Subscription contract | Source-enforced entitlement | [CONTRACT.md](https://github.com/nuxt-layers/subscription/blob/master/CONTRACT.md) |
| Workflow contract | Source-owned approval outcomes | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| Inventory contract | Stock destination | [CONTRACT.md](https://github.com/nuxt-layers/inventory/blob/master/CONTRACT.md) |
| Integrations contract | Source-owned external connections | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, security reporting, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Standards and specifications

The publication named is the version relied on.

| Entry | Weight | Relied on for | Reference |
|---|---|---|---|
| OWASP ASVS 5.0.0 | Normative | Security verification, level 2 and applicable level 3 | [OWASP ASVS 5.0.0](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/OWASP_Application_Security_Verification_Standard_5.0.0_en.pdf) |
| WCAG 2.2 | Normative | Screens, level AA | [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |
| RFC 3339 | Normative | Instants | [RFC 3339](https://www.rfc-editor.org/info/rfc3339/) |
| RFC 5646 | Normative | Language tags (BCP 47) | [RFC 5646](https://www.rfc-editor.org/info/rfc5646/) |
| FIPS 180-4 | Normative | SHA-256 definition digest | [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) |
| ECMA-402, 13th edition | Normative | Locale formatting | [ECMA-402, 13th edition](https://402.ecma-international.org/13.0/) |

# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### What this is

`@nuxt-layers/office` is the Office composition: a presentation-classified organisational archetype that gives a group an authorised workspace over source-owned people, work, places, resources, documents, alerts, reports and activity. It owns no business data and is not a separate service. [CONTRACT.md](CONTRACT.md) is the complete public surface and its status table says what exists. The *Conceptual design* row in [RESOURCES.md](RESOURCES.md) sets the scope. Code is rebuilt from the latest accepted design and CONTRACT.md; no earlier implementation or conversation is authoritative.

### Boundaries

- No database, queue, worker, scheduler, event, durable state, shared cache, search index, evidence store or public HTTP API. The delivery handler is private transport for Office's own components.
- No permission, role, policy or approval of its own. Sources authorise and commit every operation.
- Never write a source record or a setting. Settings changes are Configuration change requests submitted by the caller.
- Never import another artefact's private code. Use published exports; where a source has published no contract, use exactly the signature its conceptual design gives, as restated in CONTRACT.md. Do not invent the owner's interface.
- A change of ownership, classification, module set or dependency needs owner approval in the architecture repository first.

### Implementation

- Source directories are `shared/` (browser-safe contracts, definition and pure rules), `server/` (composition, service and delivery handler) and `app/` (components and pages); no `src/`. The core imports no Nuxt, Nitro or Vue; a test must prove it.
- Resources: `help/`, `i18n/`, `docs/`. The test specification and developer documentation belong in `docs/`.
- `capability.json`, `infrastructure-requirements.json`, `toolchain.json`, package exports and CONTRACT.md must agree. Change the contract in the same change as any public behaviour.
- Deny by default. A missing or ambiguous authority refuses. Never retry a mutation. Never report a count, state or completion that a source did not establish.
- Test doubles are explicit, isolated and refused in operational configuration.
- Keep complete host wiring within 50 lines and prove it in `examples/minimal-host`.

### Verification

Write the test specification from the governing requirements and CONTRACT.md before production code, then implement contract, isolation and failure tests first where practicable. Acceptance conditions are in CONTRACT.md under *Acceptance* and in the conceptual design. Report fixture evidence separately from real-provider evidence. Run tests or builds only when authorised.

### Writing

Clear British English. External links only in RESOURCES.md.

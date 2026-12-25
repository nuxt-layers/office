# Office

> **AI-driven development.** Developed with AI under human direction. See [Contributing](CONTRIBUTING.md).

This repository contains the Office public contract and declarations only, without implementation or release.

An optional application composition that gives an organisational group one authorised workspace over its people, work, places and resources, whether the office is remote, logical, physical, hybrid or in shared premises.

## Is it what you need?

| You want | Office |
|---|---|
| A group dashboard that brings together what a person may already see and do | Yes |
| Named presets for a group, with its places and chosen modules | Yes |
| The same composition without a user interface | Yes |
| A system of record for staff, premises, work or assets | No: each has its own owner |
| Documents, spreadsheets or an office suite | No |
| Cross-tenant dashboards, presence tracking or staff ranking | No |

## Planned capabilities

- A versioned Office definition with validated presets held by Configuration.
- Modules for people, work, spaces, assets, documents, alerts, reports and activity, each using its owner's information.
- Independent panels that show what is current, partial, unavailable or unknown.
- Optional accessible dashboard and settings screens.

## Installation and integration

Nothing can be installed yet. The [contract](CONTRACT.md#install) defines the intended package, its single composition operation and what a host supplies, so consumers can build against test doubles now.

## Dependencies

Organisation Console, Configuration, Identity, Authentication, Authorisation, Error Normalisation and Clock are required for protected use. Theme Manager is required with the screens. Every module source is optional. Some sources are specified only by their conceptual designs so far; see [what you will hit](CONTRACT.md#you-will-hit-this). Office needs no infrastructure of its own.

## Documentation

| Document | Covers |
|---|---|
| [CONTRACT.md](CONTRACT.md) | The complete public contract |
| [AGENTS.md](AGENTS.md) | Instructions for machine-assisted work |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability |
| [RESOURCES.md](RESOURCES.md) | Governing and external references |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |

Licensed under the [MIT licence](LICENSE).

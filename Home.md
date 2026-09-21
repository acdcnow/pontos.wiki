# Pontos

Home Assistant integration for **Hansgrohe Pontos** and **SYR** water meters (Trio, SafeTech+,
SafeTech+ old firmware, NeoSoft). The integration talks to the local HTTP API of the device on
port 5333 – no cloud, no account, everything stays in the local network.

This wiki documents the **concept** and the **design** of the integration for users who want to
understand how it works and for developers who want to contribute.

## Documents

| Document | Content |
|---|---|
| [Architecture Concept Document](Architecture-Concept-Document) | Why the integration is built the way it is: scope, context, architecture decisions, quality goals, risks |
| [System Design Document](System-Design-Document) | How it is built: modules, data model, services, polling and command flow, data quality rules, options, migrations, extension guide |

## Quick links

* [Repository and user documentation](https://github.com/acdcnow/pontos)
* [Releases and change log](https://github.com/acdcnow/pontos/releases)
* [Report an issue](https://github.com/acdcnow/pontos/issues)
* Device API documentation: [`documentation/readme.md`](https://github.com/acdcnow/pontos/blob/master/documentation/readme.md)

## Status

| | |
|---|---|
| Current release | 2.9.3 |
| Integration domain | `pontos` (was `hass_pontos` before 2.9.3) |
| Verified against | Home Assistant 2026.9.3 |
| Supported platforms | `sensor`, `binary_sensor`, `number`, `select`, `switch`, `time`, `valve`, `button` |
| Polling | local polling, interval configurable (default 10 s) |

## Supported devices

| Device | API base URL | Reported profiles |
|---|---|---|
| Hansgrohe Pontos Base | `/pontos-base/` | 1-8 |
| SYR Trio | `/trio/` | 1-8 |
| SYR SafeTech+ | `/trio/` | 1-8 |
| SYR SafeTech+ (old firmware) | `/safe-tec/` | 1-8 |
| SYR NeoSoft | `/neosoft/` | regeneration based, no profiles |

The available entities and services depend on the model – every model has its own declarative
configuration in `custom_components/pontos/device_config/`.

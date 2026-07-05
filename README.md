# Cognitive OS

> **Working name.** "Cognitive OS" is a placeholder title for this project and
> may change.

A long-horizon research project that intends to become a **distributed
cognitive operating system** composed of many independent services.

## Project status

**This repository currently contains only the project specification and its
supporting documentation and process.**

There is intentionally:

- **no** application code,
- **no** services, APIs, or databases,
- **no** runtime, build system, or deployment.

The purpose of this stage is to establish a clean, durable foundation —
documentation standards, templates, and repository conventions — so that design
work can begin in a disciplined, reviewable way. Nothing in this README should
be read as claiming a capability that exists today.

## What is here

| Path | Contents |
| --- | --- |
| [`docs/`](docs/) | All documentation: vision, constitution, architecture, protocols, RFCs, ADRs, glossary, diagrams, and templates. |
| [`docs/templates/`](docs/templates/) | Canonical templates for every document type. |
| [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) | Documentation standards, naming/folder conventions, and RFC/ADR numbering. |
| [`services/`](services/) | Reserved for future services. Empty by design. |
| [`shared/`](shared/) | Reserved for future shared code. Empty by design. |
| [`scripts/`](scripts/), [`tools/`](tools/) | Reserved for future automation and tooling. Empty by design. |
| [`research/`](research/), [`experiments/`](experiments/) | Reserved for research notes and prototypes. Empty by design. |
| [`assets/`](assets/), [`templates/`](templates/) | Reserved for rendered assets and future code scaffolding. Empty by design. |

Directories described as "empty by design" contain only a `README.md` that
explains their intended future purpose.

## Getting started

Everything at this stage is writing and reviewing documentation.

1. Read the [documentation standards](docs/CONVENTIONS.md).
2. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) for the contribution workflow.
3. To propose a design, open an [RFC](docs/rfc/). To record a decision, write an
   [ADR](docs/adr/). Start from the matching template in
   [`docs/templates/`](docs/templates/).

## Guiding principles

- **Documentation-first.** Ideas are specified and reviewed before anything is
  built.
- **Maintainability over speed.** This repository is intended to last for years.
- **No fiction.** Documentation describes intent and specification, never
  capabilities that do not exist.

## License

Released under the [MIT License](LICENSE).

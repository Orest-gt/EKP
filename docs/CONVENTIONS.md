# Documentation Standards and Conventions

This repository is documentation-first. Its quality is governed by the standards
below. These conventions apply to every Markdown file in the repository.

## Scope

At this stage the repository contains **only specification and documentation**.
There is no application code, no services, and no runtime. These conventions
exist so that documentation stays consistent, reviewable, and durable as the
project grows.

## Authoring standards

- Write in clear, plain English. Prefer short sentences and the active voice.
- One sentence per line is **not** required, but keep paragraphs focused.
- Every document must be self-contained: define or link terms, and state its
  own status and ownership where the template provides those fields.
- Do not claim that something exists or works unless it does. Documentation
  describes intent and specification, not fictional capabilities.
- Prefer linking over duplicating. When two documents overlap, one is the source
  of truth and the other links to it.
- All documents are authored from a template in [`docs/templates/`](templates/).
  Copy the template, fill in every section, and remove the guidance comments.

## File and folder naming conventions

- Directory names are lowercase `kebab-case`: `docs/architecture`, not
  `docs/Architecture`.
- General document file names are lowercase `kebab-case`: `design-philosophy.md`.
- Numbered documents (RFCs and ADRs) follow their own scheme (see below).
- `README.md` is the only file that uses uppercase, per convention. Repository
  meta files (`LICENSE`, `CONTRIBUTING.md`, `SECURITY.md`, etc.) keep their
  conventional uppercase names.
- Use hyphens, never spaces or underscores, in file and folder names.
- Every directory that is meant to hold documents contains a `README.md` that
  explains its purpose and conventions.

## Folder conventions

| Path                  | Purpose                                                        |
| --------------------- | -------------------------------------------------------------- |
| `docs/vision`         | Mission, long-term vision, principles, and design philosophy.  |
| `docs/constitution`   | Durable governing principles and project governance.           |
| `docs/architecture`   | Architecture overviews and service specifications (on paper).  |
| `docs/protocols`      | Protocol specifications.                                        |
| `docs/rfc`            | Requests for Comments (proposals under discussion).            |
| `docs/adr`            | Architecture Decision Records and the decision log.            |
| `docs/glossary`       | Canonical terminology.                                         |
| `docs/diagrams`       | Diagram sources (for example Mermaid); exports live in assets. |
| `docs/templates`      | Canonical templates for every document type.                   |

Top-level product directories (`services/`, `shared/`, `scripts/`, `tools/`,
`research/`, `experiments/`, `assets/`, `templates/`) are scaffolding for future
work and currently contain only a `README.md` describing their intended purpose.

## RFC numbering conventions

- RFCs live in `docs/rfc/` and are named `RFC-XXXX-short-title.md`.
- `XXXX` is a **zero-padded, four-digit, monotonically increasing** integer.
  The first RFC is `RFC-0001`.
- Numbers are allocated in order and are **never reused**, even if an RFC is
  withdrawn or rejected. A rejected RFC keeps its number and its file.
- The `Status` field is the source of truth for an RFC's lifecycle:
  `Draft → Proposed → Accepted | Rejected | Withdrawn`, and later possibly
  `Superseded`.
- A superseded RFC records the superseding RFC in its `Superseded by` field, and
  the new RFC records the old one in its `Supersedes` field.

## ADR numbering conventions

- ADRs live in `docs/adr/` and are named `ADR-XXXX-short-title.md`.
- `XXXX` is a **zero-padded, four-digit, monotonically increasing** integer.
  The first ADR is `ADR-0001`. Numbers are never reused.
- The `Status` field follows: `Proposed → Accepted | Rejected`, and later
  possibly `Deprecated` or `Superseded`.
- Every accepted ADR is indexed in the decision log at
  `docs/adr/decision-log.md`.
- A decision is never rewritten in place once accepted. To change it, add a new
  ADR that supersedes the old one and update both `Status` fields.

## Diagrams

- Prefer text-based, version-controllable diagram sources (for example Mermaid)
  stored in `docs/diagrams/`.
- Rendered/exported images (SVG or PNG) are stored in `assets/` and referenced
  from the documents that use them.

## Markdown linting

- All Markdown is linted with [markdownlint](https://github.com/DavidAnson/markdownlint).
- The rule set is defined in [`.markdownlint.yml`](../.markdownlint.yml) at the
  repository root.
- Linting runs in CI on every pull request. Documents must lint clean before
  they are merged.
- To run the linter locally, see [`CONTRIBUTING.md`](../CONTRIBUTING.md).

## Review

- Every change is made through a pull request and requires review.
- Reviews check for accuracy, adherence to these conventions, and lint
  cleanliness.

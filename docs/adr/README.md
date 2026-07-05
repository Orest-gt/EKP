# Architecture Decision Records (ADRs)

An ADR records a single architectural decision together with its context and
consequences. ADRs are immutable once accepted: to change a decision, add a new
ADR that supersedes the old one.

## Authoring

1. Copy [`../templates/adr.md`](../templates/adr.md) into this directory.
2. Name the file `ADR-XXXX-short-title.md` (see numbering below).
3. Fill in every section and open a pull request.
4. When the ADR is accepted, add a row to the
   [decision log](decision-log.md).

## Numbering conventions

- `XXXX` is a **zero-padded, four-digit, monotonically increasing** integer.
  The first ADR is `ADR-0001`.
- Numbers are allocated in order and are **never reused**.
- Short titles are lowercase `kebab-case`, for example
  `ADR-0001-monorepo-layout.md`.

## Lifecycle

The `Status` field follows:

`Proposed → Accepted | Rejected`, and later possibly `Deprecated` or
`Superseded`.

## Decision log

The [decision log](decision-log.md) is the chronological index of all accepted
decisions. It is created from
[`../templates/decision-log.md`](../templates/decision-log.md) when the first
decision is recorded.

This directory currently contains no ADRs.

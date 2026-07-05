# Requests for Comments (RFCs)

An RFC captures a proposal and the discussion around it before a decision is
made. RFCs describe *what is proposed and why*; the resulting decision is
recorded separately as an [ADR](../adr/).

## Authoring

1. Copy [`../templates/rfc.md`](../templates/rfc.md) into this directory.
2. Name the file `RFC-XXXX-short-title.md` (see numbering below).
3. Fill in every section and open a pull request.

## Numbering conventions

- `XXXX` is a **zero-padded, four-digit, monotonically increasing** integer.
  The first RFC is `RFC-0001`.
- Numbers are allocated in order and are **never reused**, even if an RFC is
  withdrawn or rejected.
- Short titles are lowercase `kebab-case`, for example
  `RFC-0001-service-boundaries.md`.

## Lifecycle

The `Status` field is the source of truth:

`Draft → Proposed → Accepted | Rejected | Withdrawn`, and later possibly
`Superseded`.

An accepted RFC that leads to a decision should be paired with an ADR. A
superseded RFC records the superseding RFC in its `Superseded by` field.

This directory currently contains no RFCs.

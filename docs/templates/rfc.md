<!--
Template: RFC (Request for Comments)
Copy this file to `docs/rfc/RFC-XXXX-short-title.md`, where XXXX is the next
zero-padded number in sequence (see docs/rfc/README.md).
Delete this comment block and any guidance notes before publishing.
-->

# RFC-XXXX — {Title}

- **Status:** Draft <!-- Draft | Proposed | Accepted | Rejected | Superseded | Withdrawn -->
- **Author:** {Name}, {email address}
- **Date:** {YYYY-MM-DD}
- **Supersedes:** {RFC link or "None"}
- **Superseded by:** {RFC link or "None"}

## Summary

A short (one paragraph) description of the proposal. A reader should understand
what is being proposed and why from this section alone.

## Motivation

Why are we doing this? What problem does it solve? What is the cost of doing
nothing? Reference concrete needs, constraints, or prior discussions.

## Goals

The specific, verifiable outcomes this proposal intends to achieve.

- {Goal.}

## Non goals

Outcomes explicitly excluded from this proposal, to bound the discussion.

- {Non-goal.}

## Architecture

Describe the proposed design. Include component responsibilities, boundaries, and
how the pieces interact. Diagrams belong in `docs/diagrams/` and are referenced
here.

## Data model

Describe the entities, their fields, ownership, invariants, and lifecycle. Avoid
implementation detail; focus on the contract.

## Interfaces

Describe the public surfaces: the operations, their inputs and outputs, and the
compatibility guarantees. Keep this implementation-agnostic.

## Protocol

Describe the wire-level or interaction protocol: message ordering, versioning,
idempotency, and any state machines involved.

## Security

Threat model, trust boundaries, authentication, authorization, data protection,
and the assumptions being made. State what is explicitly out of scope for the
threat model.

## Failure modes

Enumerate how the design can fail and how it behaves under failure: partial
outages, retries, timeouts, degraded modes, and recovery expectations.

## Testing strategy

How correctness will be established and maintained: the categories of tests,
what "done" looks like, and how regressions are prevented.

## Migration strategy

How the change is rolled out and, if applicable, rolled back. Cover backward
compatibility, data migration, and coexistence with prior versions.

## Future work

Follow-up items intentionally deferred, with enough context for a future author
to pick them up.

## References

- {Link to related RFCs, ADRs, issues, or external material.}

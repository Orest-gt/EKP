<!--
Template: Service specification
Copy this file to `docs/architecture/services/{service-name}.md` when a service
is being specified. This describes a service on paper; it does not create one.
Delete this comment block and any guidance notes before publishing.
-->

# Service Specification — {Service name}

- **Status:** Draft <!-- Draft | Proposed | Accepted | Deprecated -->
- **Owner:** {Name / Team}
- **Last updated:** {YYYY-MM-DD}
- **Related RFC:** {RFC link or "None"}

## Purpose

The single responsibility of this service, stated in one or two sentences.

## Responsibilities

What the service is responsible for.

- {Responsibility.}

## Non-responsibilities

What the service explicitly does not do, and which other service owns it.

- {Non-responsibility.}

## Interfaces

The operations the service exposes and consumes, described as contracts
(inputs, outputs, guarantees). Keep implementation-agnostic.

## Data ownership

The data this service owns, its invariants, and its lifecycle. State what data
it must never own.

## Dependencies

Upstream and downstream dependencies and the nature of each dependency.

## Failure modes and resilience

How the service degrades and recovers, and the guarantees it offers under
failure.

## Observability

The signals the service is expected to emit (logs, metrics, traces) and the
questions they must be able to answer.

## Security

Trust boundaries, authentication, authorization, and data protection
requirements.

## Open questions

Unresolved questions to be settled before implementation.

## References

- {Link to related RFCs, ADRs, protocols, or diagrams.}

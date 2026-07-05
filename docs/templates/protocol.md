<!--
Template: Protocol specification
Copy this file to `docs/protocols/{protocol-name}.md`.
Delete this comment block and any guidance notes before publishing.
-->

# Protocol — {Name}

- **Status:** Draft <!-- Draft | Proposed | Stable | Deprecated -->
- **Version:** {semver, e.g. 0.1.0}
- **Owner:** {Name / Team}
- **Last updated:** {YYYY-MM-DD}
- **Related RFC:** {RFC link or "None"}

## Purpose

What this protocol is for and the interaction it standardizes.

## Scope

What the protocol covers and, explicitly, what it does not cover.

## Terminology

Define protocol-specific terms, or link to `docs/glossary/`.

## Participants and roles

Describe the parties involved and the responsibilities of each role.

## Transport and encoding

The assumed transport, message encoding, and any framing rules. Keep this
independent of any specific implementation where possible.

## Messages

For each message, describe its purpose, fields, and constraints.

### {Message name}

- **Direction:** {sender to receiver}
- **Purpose:** {...}
- **Fields:** {field: type — meaning and constraints}

## Interaction and state

Describe the ordering of messages, the state machine, and valid transitions.

## Versioning and compatibility

How the protocol is versioned and how compatibility is negotiated and preserved.

## Error handling

Error categories, how they are signaled, and expected recipient behavior.

## Security considerations

Authentication, authorization, integrity, confidentiality, and replay
protection. State the trust boundaries and assumptions.

## References

- {Link to related RFCs, ADRs, or external standards.}

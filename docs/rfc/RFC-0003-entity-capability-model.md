# RFC-0003 — Entity and Capability Model

- **Status:** Draft <!-- Draft | Proposed | Accepted | Rejected | Superseded | Withdrawn -->
- **Author:** Orestis Gatos, <orestisgatos@gmail.com>
- **Date:** 2026-07-05
- **Supersedes:** None
- **Superseded by:** None

## Summary

This RFC defines the first **execution-level** abstraction layer of EKP: the
model by which the system transitions from the semantic definitions of
[RFC-0002 — Glossary](RFC-0002-glossary.md) to actionable computational behavior.
It formalizes the **Entity** as a structural, capability-bearing unit; the
**Capability** as an atomic executable unit with an explicit contract; the
**Entity ↔ Capability** relationship as a modular, versioned binding; the
**Task execution** model; the invariant that every Capability execution produces
**Evidence**; and the **evolution** model for Capabilities (versioning, shadow
execution, migration, and non-destructive replacement).

This is the first RFC that defines how "work happens" in EKP. It is
structural, not behavioral: it introduces no agents, no autonomous
decision-makers, and no personalities. It defines no code, APIs, database
schemas, runtime systems, or orchestration systems.

## Motivation

RFC-0001 fixed the system's principles and RFC-0002 fixed the meaning of its core
terms. Neither describes *how* work is carried out. Without an execution-level
model, later RFCs would each invent their own account of how Entities hold
functionality, how Tasks are serviced, and how Capabilities change over time —
reintroducing exactly the drift RFC-0002 was written to prevent.

This RFC supplies that shared execution model so that every future component
composes Entities and Capabilities the same way, produces Evidence the same way,
and evolves Capabilities the same way — all consistent with the Vision's demands
for traceability, append-only memory, versioned capabilities, evidence-based
reasoning, and bounded autonomy.

## Goals

- Formalize the **Entity model**: identity, type classification, role
  association, and relationship-graph connections.
- Formalize the **Capability model**: interface, output, preconditions,
  postconditions, required evidence, multi-dimensional confidence output, and
  failure modes.
- Define the **Entity ↔ Capability relationship** as a non-permanent, versioned,
  independently replaceable binding that supports modular recomposition.
- Define the **Task execution model** conceptually: capability selection,
  execution, evidence generation, state transition, and confidence-based output
  validation.
- Establish the invariant that **every Capability execution produces Evidence**.
- Define the **evolution model**: versioning, shadow execution, migration, and
  the prohibition of destructive overwrite.

## Non goals

- No code, APIs, database schemas, runtime systems, or orchestration systems are
  defined.
- No routing engine, scheduler, or execution runtime is implemented; only the
  model is defined.
- No Vision or Glossary term is redefined except where a clarification is
  strictly necessary for consistency (see *Consistency with prior RFCs*).
- No autonomous agent, behavioral AI design, or anthropomorphic actor is
  introduced.

## Architecture

### Consistency with prior RFCs

This RFC operates entirely within the semantics of RFC-0002 and reuses its terms.
Two clarifications keep this execution layer strictly consistent with the
glossary:

- **Structural, capability-bearing Entities are Nodes.** In RFC-0002, **Entity**
  is the base type and **Node** is the specialization that is addressable and
  holds **Roles** and **Capabilities**. Where this RFC speaks of an "Entity" that
  possesses Capabilities and persists in the structure, it means, in strict
  glossary terms, a **Node**. "Entity" is used here in that structural sense while
  remaining a specialization of the base Entity type.
- **A Capability's execution is realized by a Skill.** In RFC-0002, a
  **Capability** is the declared, versioned unit of functionality (*what*), and a
  **Skill** is the concrete method that realizes it (*how*). This RFC specifies
  the Capability's execution *contract* and treats the realizing **Skill** as the
  interchangeable method behind it. "Capability execution" therefore denotes the
  invocation of a Capability as realized by some Skill version.

Nothing below overrides RFC-0001 or RFC-0002; where this document adds detail, it
adds it beneath those definitions.

### Entity model

An **Entity** (structural sense; a **Node** per RFC-0002) is a persistent
structural unit that acts as a container of **Capabilities** and **State**. It is
not an agent and takes no autonomous decisions; it is the *place* at which
Capabilities are exposed and at which State is held.

An Entity is defined by four structural aspects:

- **Identity.** Every Entity has a stable, unique identifier that never changes
  for the life of the Entity and is never reused. Identity is independent of the
  Entity's current Capabilities, State, or relationships; those may change while
  identity remains fixed.
- **Type classification.** Every Entity has an explicit type that declares its
  structural kind. The type constrains which **Roles** it may hold and which
  **Capabilities** it may expose. Type is explicit and machine-interpretable.
- **Role association.** An Entity may hold zero or more **Roles** (RFC-0002). The
  held Roles scope which **Capabilities** and **Policies** apply to the Entity.
  Role associations are recorded and may change over time through recorded
  transitions.
- **Relationship-graph connections.** Entities are nodes in a typed relationship
  graph. Edges are explicit, typed relationships to other Entities (for example
  structural containment or association) and to the Capabilities the Entity
  exposes. The graph is itself expressed as **Entities** and recorded in
  **Memory**, so relationships are traceable and historical.

An Entity's current condition is captured entirely by its explicit **State**
(RFC-0002); it carries no hidden state.

### Capability model

A **Capability** is an atomic executable unit of functionality: the smallest unit
of work the system exposes and invokes as a whole. A Capability is a deterministic
or probabilistic functional unit — it maps inputs to outputs and Evidence — and
it is not autonomous: it does not choose when to run, does not act on its own
behalf, and runs only when invoked within the Task execution model.

Each Capability declares an explicit contract:

- **Interface (inputs).** The typed inputs the Capability accepts, including the
  **Context** (RFC-0002) it consumes. Inputs are explicit; a Capability may not
  depend on undisclosed inputs.
- **Output.** What the Capability produces: a result together with the
  **Evidence** of its execution and a **Confidence** output. Outputs are
  explicit and recorded.
- **Preconditions.** Conditions that MUST hold before execution — for example
  required input **Context**, required prior **Evidence**, required **State**, or
  **Policy** permissions. If preconditions are not met, the Capability is not
  executed.
- **Postconditions.** Conditions guaranteed to hold after a successful
  execution — for example that **Evidence** has been recorded and the relevant
  **State** transition has been appended to **Memory**.
- **Required Evidence.** Any **Evidence** that must be present as input for the
  execution to be valid, referenced by the Capability's preconditions.
- **Confidence output.** A **multi-dimensional Confidence** (RFC-0002) describing
  the support for the produced result along explicit dimensions (for example
  evidential support, source reliability, corroboration, temporal validity). A
  Capability never emits a single-scalar confidence.
- **Failure modes.** The explicit, enumerated ways the Capability can fail (for
  example unmet preconditions, invalid inputs, insufficient supporting Evidence,
  or an unmet postcondition), each of which is itself recorded as **Evidence**.

Every Capability is **versioned** (RFC-0001, RFC-0002); a version's contract is
immutable once published (see *Migration strategy*).

### Entity ↔ Capability relationship

The relationship between Entities and Capabilities is a **binding**, not
ownership:

- **Entities possess or expose Capabilities.** An Entity exposes a set of
  Capabilities that may be invoked at that Entity. The binding is a typed edge in
  the relationship graph and references a **specific Capability version**.
- **Capabilities are not permanently tied to a single Entity.** The same
  Capability (and version) may be exposed by more than one Entity, and a
  Capability's definition is independent of any Entity that exposes it.
- **Capabilities are versioned and replaced independently.** A binding can be
  updated to reference a newer Capability version without changing the Entity's
  identity, and a Capability version can evolve without changing the Entity.
- **Entities gain and lose Capabilities over time.** Bindings are added and
  removed through recorded transitions appended to **Memory**; the history of what
  an Entity exposed, and when, is fully reconstructable.

This binding model exists to support **modular recomposition**: the system's
behavior is changed by re-binding Entities to different Capabilities and versions,
not by rewriting Entities. It is the structural expression of the Vision's
replaceable-components principle.

### Task execution model

A **Task** (RFC-0002) is serviced by Capabilities through the following
conceptual model. This describes *what happens*, not a routing engine or runtime,
neither of which is defined here.

1. **Admission.** A Task enters execution with an explicit objective and a
   bounded **Context** (RFC-0002).
2. **Capability selection (routing, conceptual).** The Task's objective and
   inputs are matched against the Capabilities exposed by Entities, filtered by
   preconditions, **Role** scope, and **Policy**. The selection of a specific
   Entity-and-Capability-version is recorded as a **Decision** (RFC-0002) and
   therefore references the **Evidence** and **Context** on which it is based.
   The concrete selection algorithm is intentionally left to a later RFC.
3. **Execution.** The selected **Capability** is invoked (realized by a **Skill**)
   over the Task's **Context** and inputs, provided its preconditions hold.
4. **Evidence generation.** The execution produces **Evidence** (see *Evidence
   generation* below). This step is mandatory and occurs for both success and
   failure.
5. **State transition.** The Task's **State**, and the **State** of any affected
   Entities, are updated through recorded transitions appended to **Memory**.
6. **Output validation via Confidence.** The Capability's postconditions are
   checked and its multi-dimensional **Confidence** output is evaluated against
   the applicable **Policy**. If postconditions are unmet or Confidence is
   insufficient, the outcome is handled as a failure (see *Failure modes*).
   Any irreversible action remains subject to the explicit-approval requirement of
   RFC-0001 before it is executed.

A Task may involve several such executions; each follows the same model and each
appends its own Evidence and State transitions.

### Evidence generation

Every Capability execution MUST produce **Evidence** (RFC-0002). This is an
invariant of the execution model, not an option. Each such Evidence record:

- **Is traceable.** It references its source: the Entity, the Capability version,
  and the realizing Skill version that produced it.
- **Includes input context.** It records the **Context** and inputs the execution
  consumed.
- **Includes the output result.** It records what the execution produced.
- **Includes confidence metadata.** It records the multi-dimensional
  **Confidence** output associated with the result.
- **Is immutable and append-only.** It is written once to **Memory** and never
  edited or deleted; a correction is a new, superseding Evidence record.

Because every execution — successful or failed — yields such a record, the
history of all work performed in the system is complete and auditable by
construction.

## Data model

No schema or storage design is defined (see *Non goals*). Structurally, the model
implies only concepts already grounded in RFC-0002: Entities with stable
identity and explicit **State**; a typed **relationship graph** whose edges
(including Entity–Capability bindings) are themselves recorded; Capability
versions with explicit contracts; and Evidence records produced by executions.
Each of these is an **Entity** recorded in append-only **Memory**. Their concrete
representation is deferred to a later RFC.

## Interfaces

This RFC defines the **Capability interface** only as a conceptual contract —
the inputs a Capability accepts, the outputs and Evidence it produces, and its
pre- and postconditions — as described in the *Capability model*. It defines no
API, signature, or wire format. Any future concrete interface MUST preserve this
contract: explicit typed inputs, explicit outputs with Evidence and
multi-dimensional Confidence, and enforced pre- and postconditions.

## Protocol

The *Task execution model* above is a conceptual interaction sequence, not a wire
protocol. Any future protocol that carries Task admission, Capability selection,
execution, Evidence generation, and State transitions between **Nodes** MUST
preserve the ordering and the invariants defined here — in particular that
selection is recorded as a **Decision**, that every execution emits **Evidence**,
and that all **State** transitions are appended to **Memory**. Concrete protocol
definitions are deferred to a later RFC.

## Security

- **Bounded, non-autonomous execution.** Capabilities do not self-invoke and hold
  no autonomy; they run only within the Task execution model and only when their
  preconditions and applicable **Policy** permit. Irreversible actions require
  explicit approval per RFC-0001.
- **Policy at selection and execution.** **Policy** (RFC-0002) is evaluated during
  Capability selection and before execution; a Capability cannot be selected or
  executed outside the bounds of the Roles and Policies that apply to the Entity.
- **Auditability by construction.** Mandatory Evidence generation, append-only
  **Memory**, and explicit **State** mean every execution is traceable to the
  Entity, Capability version, and Skill version responsible.

Concrete threat models, authentication, and authorization mechanisms are out of
scope and deferred to dedicated security RFCs.

## Failure modes

- **Unmet preconditions.** A Capability whose preconditions do not hold is not
  executed; the attempt is recorded as **Evidence**.
- **Execution failure.** A Capability may fail during execution (invalid inputs,
  insufficient required Evidence, internal error of the realizing Skill). The
  failure and its cause are recorded as **Evidence**, and the Task **State**
  transitions accordingly.
- **Unmet postconditions or insufficient Confidence.** If postconditions are not
  satisfied or the multi-dimensional **Confidence** is below the Policy
  threshold, the output is not treated as valid; the outcome is recorded and
  handled as a failure.
- **Binding drift.** An Entity bound to a withdrawn or deprecated Capability
  version is a recorded, detectable condition; because bindings reference explicit
  versions, such drift is visible rather than silent.
- **Shadow-execution leakage.** A new version under shadow evaluation that
  attempted to affect authoritative **State** or take an irreversible action would
  violate the evolution model; the model forbids shadow executions from producing
  authoritative effects (see *Migration strategy*).

## Testing strategy

- **Conformance.** Later components can be checked to ensure Entities, Capability
  contracts, bindings, and executions follow this model and use RFC-0002 terms
  correctly.
- **Contract checks.** A Capability version can be checked against its declared
  interface, preconditions, and postconditions.
- **Shadow execution as evaluation.** The evolution model's shadow execution (see
  *Migration strategy*) is itself the mechanism by which a new Capability version
  is evaluated against the active version on real inputs before promotion,
  producing comparative **Evidence** without authoritative effect.
- **Documentation linting.** This document is linted under the repository
  documentation standards in continuous integration.

## Migration strategy

This section defines the **evolution model** for Capabilities. It applies both to
this RFC's own place in the sequence (it follows RFC-0002 and adds beneath it) and,
more importantly, to how Capabilities change over time.

- **Versioning.** Capabilities are versioned as `v1`, `v2`, `v3`, and so on. A
  published version's contract and behavior are immutable; any change is a new
  version. Realizing **Skills** are likewise versioned, so a Capability version's
  behavior can be reproduced.
- **Shadow execution.** A new Capability version may be run in **shadow**: invoked
  in parallel with the active version over the same inputs, producing **Evidence**
  for comparison but **not** authoritative outputs, **State** changes, or
  irreversible actions. Shadow execution is how a new version is evaluated safely
  against the incumbent.
- **Migration from old to new.** After a new version's shadow **Evidence** meets
  the promotion criteria defined by **Policy**, Entity–Capability bindings are
  updated to reference the new version. Migration is a recorded set of binding
  transitions, not a rewrite of Entities.
- **No destructive overwrite.** A superseded Capability version is **retained**,
  consistent with append-only **Memory**. It may be deprecated and later retired
  from active use, but it and its Evidence are never deleted or overwritten, so
  past executions remain interpretable and reproducible.

## Future work

- Define the concrete **Capability selection** model (the routing logic left
  conceptual here) in a dedicated RFC.
- Define the concrete dimensions and evaluation of **Confidence** used for output
  validation.
- Define **Policy** enforcement points and the promotion criteria for shadow-to-
  active migration.
- Define the concrete representation of Entities, bindings, and Evidence records
  once a data-model RFC is undertaken.

## References

- [RFC-0001 — Vision](RFC-0001-vision.md)
- [RFC-0002 — Glossary](RFC-0002-glossary.md)
- Repository RFC template: [`docs/templates/rfc.md`](../templates/rfc.md)
- RFC process and numbering: [`docs/rfc/README.md`](README.md)
- Documentation standards: [`docs/CONVENTIONS.md`](../CONVENTIONS.md)

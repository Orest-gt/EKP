# RFC-0002 — Glossary

- **Status:** Draft <!-- Draft | Proposed | Accepted | Rejected | Superseded | Withdrawn -->
- **Author:** Orestis Gatos, <orestisgatos@gmail.com>
- **Date:** 2026-07-05
- **Supersedes:** None
- **Superseded by:** None

## Summary

This RFC defines the **canonical semantic primitives** of EKP (working name:
*Cognitive Organizational System*). It is not a dictionary; it is the **semantic
contract** of the system. Every future RFC, component, and design decision MUST
use these terms with exactly the meaning defined here.

The glossary defines fifteen core terms — Task, Evidence, Claim, Memory,
Knowledge, Capability, Skill, Policy, Decision, State, Entity, Node, Role,
Context, and Confidence — as structural, machine-interpretable concepts. The
definitions are consistent with [RFC-0001 — Vision](RFC-0001-vision.md) and
binding on all later work.

This document defines no implementation, storage, API, schema, or code. It
defines meaning only.

## Motivation

A long-lived, model-agnostic system that must remain traceable and auditable
cannot tolerate semantic drift. If "evidence", "claim", "knowledge", or
"decision" mean different things in different components, the guarantees promised
by the Vision — traceability, evidence-based reasoning, append-only memory,
versioned capabilities — cannot hold, because they would rest on inconsistent
foundations.

This RFC removes that ambiguity by fixing a single, shared meaning for each core
term. The definitions are written to be interpreted consistently by both human
readers and automated systems, so that conformance can be checked rather than
assumed.

## Goals

- Define each mandatory term precisely, structurally, and unambiguously.
- Make the definitions mutually consistent, with explicit relationships and no
  contradictions.
- Encode the Vision's critical rules directly into the definitions: memory is
  append-only; evidence is traceable to a source; knowledge derives from
  evidence, not assumption; confidence is multi-dimensional; state is explicit
  and machine-trackable; decisions reference evidence and context.
- Provide, for every term, its properties, lifecycle (where applicable),
  relationships, at least one system-relevant example, and its constraints
  (what it is not).
- Establish this glossary as the binding semantic reference for all future RFCs.

## Non goals

- No implementation, storage system, API, schema, or code structure is defined.
- No new system component or service is introduced beyond the semantic
  primitives required for clarity.
- No selection of a model, vendor, runtime, or representation is made.
- This RFC does not define the concrete processes that operate over these terms;
  those are the subject of later RFCs, which must nonetheless use these
  definitions.

## Architecture

This section is the substance of the RFC: the canonical definitions. Each term
is defined structurally, without anthropomorphism. Terms in **bold** within a
definition refer to other entries in this glossary.

The primitives form a layered semantic model:

- **Entity** is the base concept; every other tracked thing is an Entity.
- **Evidence**, **Claim**, **Knowledge**, and **Confidence** form the epistemic
  layer (what is known, and how well).
- **Memory** and **State** form the record layer (what is retained, and current
  condition).
- **Task**, **Decision**, **Policy**, **Capability**, and **Skill** form the
  operational layer (what is done, under what rules, with what abilities).
- **Node**, **Role**, and **Context** form the structural layer (where, as what,
  and within what scope).

### Entity

- **Definition:** The base semantic type of EKP. An Entity is any distinct,
  uniquely identifiable element that the system tracks. Every other primitive in
  this glossary that the system records is a specialization of Entity.
- **Properties:** Has a stable, unique identity; has an explicit **State**; is
  recorded in **Memory**; is typed (its kind is explicit); is attributable
  (its origin is recorded).
- **Lifecycle:** Comes into existence when first recorded; thereafter it is only
  ever appended to or superseded by later records, never destroyed in place
  (consistent with append-only **Memory**).
- **Relationships:** Generalizes **Task**, **Evidence**, **Claim**,
  **Knowledge**, **Decision**, **Node**, **Role**, and other tracked kinds. Has
  a **State**; is stored in **Memory**.
- **Examples:** A specific **Task**, a single **Evidence** record, and a **Node**
  are all Entities, each with its own identity and state.
- **Constraints:** An Entity is not anonymous (it must be identifiable) and not
  stateless (its state is explicit). It is not a value or a transient variable;
  ephemeral, unrecorded data is not an Entity.

### Task

- **Definition:** A recorded unit of requested work with an explicit objective. A
  Task expresses *what is to be achieved*, together with the **Context** in which
  it is to be pursued and the constraints that apply to it.
- **Properties:** Has an objective; has an explicit **State** (for example
  pending, active, blocked, completed, or abandoned); is bounded by a
  **Context**; is governed by **Policy**; may require one or more
  **Capabilities**.
- **Lifecycle:** Created with an objective and Context; transitions through
  explicit States as work proceeds; terminates in a recorded outcome
  (completed or abandoned). All transitions are recorded in **Memory**.
- **Relationships:** Operates within a **Context**; may produce **Evidence**,
  **Claims**, and **Decisions**; is subject to **Policy**; may be associated with
  a **Role** or **Node** responsible for it; consumes **Capabilities** realized
  by **Skills**.
- **Examples:** "Gather and evaluate evidence bearing on claim C-1042 and record
  the result" is a Task with a defined objective, Context, and completion
  condition.
- **Constraints:** A Task is not an action that executes itself and not a
  guarantee of any outcome. It is not a **Decision** (a Task may lead to
  Decisions but is not one) and cannot bypass **Policy**.

### Evidence

- **Definition:** A recorded observation or datum that supports or refutes one or
  more **Claims** and is always traceable to an identified source.
- **Properties:** Has a source reference (mandatory); is immutable once recorded;
  carries provenance (how and when it was obtained); may bear on multiple
  **Claims**; contributes to **Confidence**.
- **Lifecycle:** Obtained from a source and recorded in **Memory**; never edited
  or deleted; if found to be in error, it is superseded by new Evidence rather
  than altered.
- **Relationships:** Supports or refutes **Claims**; is the sole basis of
  **Knowledge**; feeds **Confidence**; is referenced by **Decisions**; is an
  **Entity** stored in **Memory**.
- **Examples:** A recorded measurement, a cited source document, or the logged
  output of a prior **Task**, each with an explicit reference to where it came
  from, is Evidence.
- **Constraints:** Evidence is not an assumption, an opinion, or an unattributed
  assertion. Evidence without a traceable source is invalid by definition and is
  not Evidence. It is not **Knowledge** and is not a **Claim**.

### Claim

- **Definition:** A proposition asserted within the system that can be supported
  or refuted by **Evidence** and that carries a **Confidence**. A Claim states
  that something is the case; it is not, by itself, established truth.
- **Properties:** Is a well-formed proposition; is linked to the **Evidence**
  that bears on it; carries a **Confidence**; has an explicit **State** (for
  example open, supported, refuted, or retired).
- **Lifecycle:** Proposed; accumulates supporting or refuting **Evidence**; its
  **Confidence** is updated accordingly; may become **Knowledge** when
  sufficiently supported, or be refuted. Each change is appended to **Memory**.
- **Relationships:** Is evaluated against **Evidence**; carries **Confidence**;
  may be promoted to **Knowledge**; is referenced by **Decisions**; is an
  **Entity**.
- **Examples:** "Source S is reliable for domain D" is a Claim: it is a
  proposition, it is testable against Evidence, and it carries a Confidence.
- **Constraints:** A Claim is not truth and not **Knowledge** until justified by
  **Evidence**. It is not itself Evidence, and it may not be treated as
  established solely because a model produced it.

### Knowledge

- **Definition:** The body of **Claims** that are justified by sufficient
  **Evidence** to be treated as established within the system. Knowledge is
  derived from Evidence, never from assumption.
- **Properties:** Is evidence-derived; is traceable to the **Evidence** and
  **Claims** it rests on; carries **Confidence**; is versioned as its supporting
  evidence changes.
- **Lifecycle:** Emerges when a **Claim** accrues sufficient supporting
  **Evidence**; may be revised or retracted if new Evidence refutes it, by
  appending a superseding record. Prior Knowledge states remain in **Memory**.
- **Relationships:** Derived from **Claims** and their **Evidence**; carries
  **Confidence**; informs **Decisions** and **Context**; is an **Entity**.
- **Examples:** After multiple corroborating Evidence records, the Claim "Source
  S is reliable for domain D" is promoted to Knowledge, with a reference to the
  Evidence that justifies it.
- **Constraints:** Knowledge is not assumption, belief, or model output taken on
  faith. It cannot exist without supporting **Evidence**, and it is not
  permanent — it is revisable in light of new Evidence.

### Capability

- **Definition:** A declared, versioned class of operations that the system is
  able to perform. A Capability specifies *what* the system can do, independent
  of any particular method of doing it.
- **Properties:** Is explicitly declared; is versioned (all capabilities are
  versioned); is model-agnostic; is realized by one or more **Skills**; is
  constrained by **Policy**.
- **Lifecycle:** Declared with a version; may be superseded by a new version;
  may be deprecated or withdrawn. Each version change is recorded.
- **Relationships:** Realized by **Skills**; held by **Nodes** and exercised via
  **Roles**; governed by **Policy**; required by **Tasks**; is an **Entity**.
- **Examples:** "Evidence retrieval, version 2" is a Capability: a declared,
  versioned class of operations, independent of which method implements it.
- **Constraints:** A Capability is not an implementation and not a **Skill** (it
  is the declared ability, not the concrete method). It cannot be unversioned,
  and it cannot exceed the bounds set by **Policy**.

### Skill

- **Definition:** A concrete, versioned method that realizes part or all of a
  **Capability**. A Skill specifies *how* an operation is carried out, described
  independently of any specific model or runtime.
- **Properties:** Is versioned; realizes a **Capability**; is replaceable; is
  model-agnostic in specification; has explicit inputs it consumes and outputs
  it records.
- **Lifecycle:** Defined with a version; may be revised (new version), replaced,
  or retired without changing the **Capability** it serves, consistent with the
  Vision's component replaceability.
- **Relationships:** Realizes a **Capability**; may be invoked in service of a
  **Task**; governed by **Policy**; is an **Entity**.
- **Examples:** Two different Skills — for instance "keyword retrieval" and
  "semantic retrieval" — may each realize the "Evidence retrieval" Capability
  and be interchanged without redefining that Capability.
- **Constraints:** A Skill is not the **Capability** itself and not tied to a
  specific model. It cannot grant abilities beyond its declared Capability, and
  it cannot be unversioned.

### Policy

- **Definition:** A binding set of rules and constraints that govern what
  **Tasks**, **Capabilities**, **Skills**, and **Decisions** are permissible, and
  under what conditions. Policy encodes the system's governance, including the
  requirement for explicit approval of irreversible actions.
- **Properties:** Is explicit and machine-checkable; is versioned; is binding;
  has scope (the **Entities** or **Contexts** it applies to); is auditable.
- **Lifecycle:** Enacted with a version; may be amended or superseded by a new
  version; enforcement outcomes are recorded in **Memory**.
- **Relationships:** Governs **Tasks**, **Capabilities**, **Skills**, and
  **Decisions**; is associated with **Roles** and **Nodes**; constrains what may
  occur within a **Context**; is an **Entity**.
- **Examples:** "An irreversible action requires explicit approval before
  execution" is a Policy, consistent with the medium-autonomy model of RFC-0001.
- **Constraints:** Policy is not advisory and not implicit. It cannot be
  bypassed by any **Task**, **Capability**, or **Skill**, and it is not
  self-modifying without a recorded, governed change.

### Decision

- **Definition:** A recorded selection among alternatives that always references
  the **Evidence** and **Context** on which it is based. A Decision is the point
  at which the system commits to a course among options.
- **Properties:** References **Evidence** and **Context** (both mandatory);
  carries a **Confidence**; is subject to **Policy**; may require approval; is
  immutable once recorded.
- **Lifecycle:** Formulated from **Evidence**, **Knowledge**, and **Context**;
  checked against **Policy**; approved where required; recorded in **Memory**.
  A later Decision may supersede it, but the original is retained.
- **Relationships:** References **Evidence** and **Context**; draws on
  **Knowledge**; governed by **Policy**; may authorize a **Task**; carries
  **Confidence**; is an **Entity**.
- **Examples:** "Select retrieval Skill A over Skill B for Task T, based on
  Evidence E and within Context C" is a Decision that records its Evidence and
  Context.
- **Constraints:** A Decision is not valid if it does not reference **Evidence**
  and **Context**. It is not an assumption, and it cannot authorize an
  irreversible action absent the approval its **Policy** requires.

### State

- **Definition:** The explicit, machine-trackable condition of an **Entity** at a
  given point in the **Memory** record. State makes the current and historical
  condition of every Entity observable.
- **Properties:** Is explicit (never hidden); is machine-trackable; is
  attributable to a point in the **Memory** record; is enumerable (its possible
  values are defined for each Entity kind).
- **Lifecycle:** Changes only through recorded transitions; every transition is
  appended to **Memory**; the sequence of States is fully reconstructable.
- **Relationships:** Belongs to an **Entity**; its transitions are recorded in
  **Memory**; transitions may result from **Decisions** or **Tasks**.
- **Examples:** A **Task** moving from "active" to "completed" is a State
  transition, recorded with its cause and time.
- **Constraints:** State is never hidden or implicit (the Vision prohibits hidden
  state). It cannot change without a recorded transition, and it is not derived
  guesswork — it is explicit.

### Memory

- **Definition:** The append-only, ordered record of all **Entities** and their
  **State** transitions. Memory is the authoritative history of the system.
- **Properties:** Is append-only by definition; is ordered; is immutable with
  respect to existing entries; is complete (all recorded Entities and
  transitions reside in it); is traceable.
- **Lifecycle:** Grows monotonically. Entries are only ever added. Corrections
  are new, superseding entries; nothing already written is edited or removed.
- **Relationships:** Stores every **Entity**; records every **State**
  transition; is the source of **traceability** for **Evidence**, **Claims**,
  **Knowledge**, and **Decisions**.
- **Examples:** The ordered sequence of all Evidence recorded, Claims raised,
  and Decisions made — each retained even after being superseded — constitutes
  Memory.
- **Constraints:** Memory is not mutable storage and not a cache. It cannot be
  rewritten in place, cannot silently drop entries, and is not a snapshot of
  only the latest state — history is retained.

### Node

- **Definition:** An addressable structural unit within the system's
  organization: a locus that can hold **Roles** and **Capabilities** and to which
  **Entities** such as **Tasks** may be attributed. A Node is a position in the
  system's topology, not a person.
- **Properties:** Is uniquely addressable; holds zero or more **Roles**; may hold
  **Capabilities**; has an explicit **State**; is governed by **Policy**.
- **Lifecycle:** Established within the structure; may take on or shed **Roles**
  and **Capabilities** through recorded changes; may be retired. All changes are
  recorded.
- **Relationships:** Holds **Roles** and **Capabilities**; may be responsible for
  **Tasks**; is subject to **Policy**; is an **Entity**.
- **Examples:** A structural unit designated to hold the "Evidence retrieval"
  Capability under a defined Role is a Node.
- **Constraints:** A Node is not a person and must not be described
  anthropomorphically. It is not an agent that "thinks" or "wants"; it is a
  structural position defined by its **Roles**, **Capabilities**, and **State**.

### Role

- **Definition:** A named set of responsibilities and permitted operations that
  can be assigned to a **Node**. A Role defines *as what* a Node participates and
  which **Capabilities** and **Policies** apply to it.
- **Properties:** Is named; specifies responsibilities and permissions; is
  associated with **Capabilities** and **Policy**; is assignable to **Nodes**;
  is versioned.
- **Lifecycle:** Defined; assigned to and revoked from **Nodes** through recorded
  changes; may be amended by a new version.
- **Relationships:** Assigned to **Nodes**; scopes applicable **Capabilities**
  and **Policy**; relevant to responsibility for **Tasks**; is an **Entity**.
- **Examples:** An "evidence-reviewer" Role grants the permissions and
  Capabilities required to evaluate Evidence for Claims, and can be assigned to a
  Node.
- **Constraints:** A Role is not a **Node** and not a person. It confers no
  ability beyond the **Capabilities** and **Policy** associated with it, and it
  is not implicit — assignment is recorded.

### Context

- **Definition:** The bounded, explicit set of information — relevant
  **Evidence**, **Knowledge**, **State**, and scope — that applies to a **Task**
  or **Decision** at a given point. Context delimits what information is in scope.
- **Properties:** Is explicit and bounded; references the **Entities** it
  includes; is attributable to a point in **Memory**; is reconstructable.
- **Lifecycle:** Assembled for a **Task** or **Decision**; may be extended by
  recorded additions; the exact Context used by a **Decision** is retained for
  traceability.
- **Relationships:** Scopes **Tasks** and **Decisions**; composed of
  **Evidence**, **Knowledge**, and **State**; referenced by **Decisions**; is an
  **Entity**.
- **Examples:** For a Decision about which retrieval Skill to use, the Context is
  the specific Evidence, Knowledge, and constraints considered at that moment.
- **Constraints:** Context is not unbounded and not implicit. It is not a hidden
  backdrop; the information it comprises is explicitly identified and recorded.

### Confidence

- **Definition:** A multi-dimensional measure of how well a **Claim**,
  **Knowledge** item, or **Decision** is supported. Confidence is not a single
  scalar; it expresses support along several explicit dimensions.
- **Properties:** Is multi-dimensional (for example evidential support, source
  reliability, corroboration, and temporal validity); each dimension is explicit
  and attributable; is derived from **Evidence**; is revisable.
- **Lifecycle:** Assigned when a **Claim**, **Knowledge** item, or **Decision** is
  recorded; updated as supporting **Evidence** changes; each update is appended
  to **Memory**.
- **Relationships:** Attached to **Claims**, **Knowledge**, and **Decisions**;
  derived from **Evidence**; informs but does not replace **Policy** checks.
- **Examples:** A Claim may hold high evidential support but low temporal
  validity (its supporting Evidence is old) — a state a single scalar could not
  express, but the multi-dimensional Confidence can.
- **Constraints:** Confidence is not a single number and not a probability of
  truth on its own. It is not a substitute for **Evidence**, and a high
  Confidence does not convert a **Claim** into **Knowledge** without the
  underlying Evidence.

## Data model

No schema, storage design, or representation is defined by this RFC (see
*Non goals*). The terms above are semantic primitives, not data structures. Any
future data model must represent these primitives without contradicting their
definitions — in particular, it must preserve append-only **Memory**, explicit
**State**, mandatory source references for **Evidence**, and multi-dimensional
**Confidence**. The concrete representation is deferred to a later RFC.

## Interfaces

No interfaces or APIs are defined by this RFC (see *Non goals*). Every future
interface that exchanges any of these primitives MUST use them with the meaning
defined here; an interface that redefined, narrowed, or conflated these terms
would violate this semantic contract.

## Protocol

No protocol is defined by this RFC (see *Non goals*). Any future protocol that
carries **Evidence**, **Claims**, **Decisions**, or other primitives between
**Nodes** MUST preserve these definitions and their constraints — for example
the traceability of **Evidence** and the append-only nature of **Memory**.

## Security

The definitions carry security-relevant guarantees that later RFCs must uphold:

- **Traceability by construction.** Because **Evidence** must reference a source,
  **Memory** is append-only, and **State** is explicit, the semantic model is
  auditable rather than opaque.
- **Governed action.** **Policy** is binding and machine-checkable, and
  **Decisions** cannot authorize irreversible actions without the approval Policy
  requires — the semantic encoding of the Vision's safety boundary.
- **No hidden state.** **State** and **Context** are explicit by definition,
  leaving no undisclosed condition to influence behavior.

Concrete threat models and enforcement mechanisms are out of scope and deferred
to dedicated security RFCs.

## Failure modes

- **Semantic drift.** Divergent use of a term across components would undermine
  every downstream guarantee. Guarded by making this glossary binding and
  checkable.
- **Assumption masquerading as knowledge.** Treating unsupported **Claims** as
  **Knowledge** would corrupt reasoning. Guarded by defining Knowledge as
  strictly evidence-derived.
- **Unattributed evidence.** Accepting **Evidence** without a source would break
  traceability. Guarded by making a source reference mandatory to the definition.
- **Scalar confidence.** Collapsing **Confidence** into one number would hide
  distinctions such as stale support. Guarded by the multi-dimensional
  definition.
- **Hidden state.** Any implicit condition would violate the model. Guarded by
  the explicit definitions of **State** and **Context**.

## Testing strategy

This RFC defines meaning, not software, so verification is a matter of
**conformance and consistency**:

- Every later RFC and component definition can be checked for use of these terms
  with their defined meaning; a contradiction is a defect in the later document,
  not in this one.
- The definitions can be checked against one another for internal consistency
  (the relationships stated here are mutually referential and non-contradictory).
- The document is linted under the repository documentation standards as part of
  continuous integration.

## Migration strategy

This is the first glossary; there is nothing to migrate from. Its own evolution
is governed like any binding document: a term is changed only by a superseding
RFC that amends this one, with the change recorded as an ADR. Prior definitions
are retained (consistent with append-only **Memory**), so that documents written
against an earlier definition remain interpretable.

## Future work

- Author RFCs that specify processes operating over these primitives (for
  example how **Evidence** is gathered, how **Claims** are promoted to
  **Knowledge**, and how **Decisions** are approved), each using this glossary.
- Define the concrete dimensions and calculation of **Confidence** in a dedicated
  RFC.
- Define **Policy** enforcement and the approval workflow for irreversible
  actions in a security RFC.
- Once ratified, mirror the accepted terms into
  [`docs/glossary/`](../glossary/) as the browsable canonical glossary, kept in
  sync with this RFC.

## References

- [RFC-0001 — Vision](RFC-0001-vision.md)
- Repository RFC template: [`docs/templates/rfc.md`](../templates/rfc.md)
- Glossary template and structure: [`docs/templates/glossary.md`](../templates/glossary.md)
- RFC process and numbering: [`docs/rfc/README.md`](README.md)
- Documentation standards: [`docs/CONVENTIONS.md`](../CONVENTIONS.md)

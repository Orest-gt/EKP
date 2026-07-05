# RFC-0006 — Knowledge Derivation Layer

- **Status:** Draft <!-- Draft | Proposed | Accepted | Rejected | Superseded | Withdrawn -->
- **Author:** Orestis Gatos, <orestisgatos@gmail.com>
- **Date:** 2026-07-05
- **Supersedes:** None
- **Superseded by:** None

## Summary

This RFC defines the **Knowledge Derivation Layer** of EKP: the reusable
intelligence layer that transforms **Evidence** (RFC-0005) into structured,
versioned **Knowledge** (RFC-0002). It is the first layer where abstraction
becomes explicit, structured, and versioned.

Knowledge is defined as a **hybrid** of two traceable layers:

- **evidence-linked atomic facts** — the grounded layer, each bound directly to
  Evidence; and
- **abstracted knowledge structures** — the derived layer, generalized from the
  grounded layer.

Both layers remain **fully traceable back to Evidence**. **No Knowledge exists
without Evidence lineage.** Knowledge is always derived, never independent truth,
and never raw data. This RFC specifies how Knowledge is derived, structured,
versioned, and used, how abstraction preserves traceability across defined
levels, how contradictory Evidence produces competing Knowledge branches rather
than deletions, and how Knowledge Confidence is derived from Evidence.

It defines architecture only: no code, databases, storage systems, inference
engines, or runtime logic.

## Motivation

RFC-0005 established Evidence as the immutable, authoritative ground truth, but
Evidence alone is not directly reusable for reasoning at scale: it is atomic,
voluminous, and event-shaped. The system needs a layer that turns accumulated
Evidence into reusable, structured interpretations — while never becoming an
independent source of truth that could drift away from the Evidence beneath it.

This is the danger the Knowledge Derivation Layer must avoid: an abstraction layer
that "believes" things Evidence does not support. This RFC prevents that by
requiring every Knowledge unit to carry mandatory Evidence lineage, by deriving
all Confidence from Evidence, by forbidding orphan abstraction, and by making
Knowledge advisory (it supports routing and decisions but never executes actions
or holds decision authority).

## Goals

- Define **Knowledge** as a structured, versioned, always-derived abstraction over
  Evidence, distinct from raw data and from independent truth.
- Define the **derivation process** from Evidence to Knowledge, with mandatory
  Evidence references at every step.
- Define **Knowledge structure**, including source Evidence references,
  abstraction level, derived Confidence, version, and dependencies.
- Define the **abstraction model** (levels 0–3) such that every higher level
  preserves links to lower levels and to Evidence — no orphan abstraction.
- Define **versioning** with no overwrite and retained history.
- Define **contradiction handling** producing competing branches, with external
  resolution.
- Define **utilization** (advisory support, not decision authority) and the
  **Evidence-derived Confidence** model.

## Non goals

- No code, storage schema, database, inference engine, or runtime is defined.
- No concrete generalization algorithm, pattern-mining method, or confidence
  formula is mandated; this RFC defines the model and its invariants.
- No autonomous reasoning entity or "belief" mechanism is introduced.
- Knowledge is **not** detached from Evidence lineage under any circumstance.
- No Glossary or prior-RFC term is redefined; this RFC refines Knowledge within
  its existing definition.

## Architecture

### Consistency with prior RFCs

This layer builds on established terms and rules: **Knowledge**, **Evidence**,
**Confidence**, **Decision**, **Task**, **Capability**, **Entity**, **State**,
**Memory** (RFC-0002); the execution/decision layers (RFC-0003, RFC-0004); and the
Evidence log-and-graph, four Confidence dimensions, and contradiction handling
(RFC-0005). In particular:

- RFC-0002 defined **Knowledge** as strictly evidence-derived; this RFC gives it
  structure, abstraction levels, and versioning without weakening that rule.
- Knowledge Confidence reuses the four dimensions defined in RFC-0005
  (`truth_confidence`, `source_confidence`, `reasoning_confidence`,
  `execution_confidence`), derived — never asserted.
- Contradiction resolution remains **external**, performed by the Decision Layer
  (RFC-0004); this layer only forms and records competing branches.

Knowledge units are **Entities** recorded in append-only **Memory**; like the
Evidence graph, derived Knowledge is a projection that never overrides the
authoritative Evidence log.

### Definition of Knowledge

**Knowledge** is:

- a **structured, versioned abstraction over Evidence**;
- a **reusable interpretation layer** for reasoning and decision support; and
- a **non-atomic construct** derived from one or more Evidence items.

Knowledge is **not** raw data, is **not** independent truth, and is **always
derived**. A Knowledge unit that cannot be traced to Evidence is invalid by
definition.

### The hybrid model

- **Evidence-linked atomic facts (grounded layer).** The lowest layer of
  Knowledge: minimally-abstracted units each bound directly to specific Evidence
  items. These are the anchors through which all higher Knowledge remains traceable
  to Evidence.
- **Abstracted knowledge structures (derived layer).** Higher-level units
  (patterns, rules, models, constraints) generalized from grounded facts and from
  other abstractions. Each derived unit references the lower-level units and,
  transitively, the Evidence that grounds them.

Both layers are traceable to Evidence at all times. The grounded layer provides
direct lineage; the derived layer provides lineage through its dependencies down
to the grounded layer and thence to Evidence.

### Knowledge derivation process

Knowledge is created by the following conceptual process. Every step records its
inputs and outputs, and no step may produce Knowledge without explicit Evidence
references.

1. **Evidence aggregation.** Relevant Evidence items are gathered from the
   Evidence graph (RFC-0005).
2. **Pattern identification.** Recurring or related structures are identified
   across the aggregated Evidence (for example repeated results, stable
   relationships, or consistent edges).
3. **Consistency validation.** The candidate is checked for internal consistency
   and against existing Knowledge and Evidence; detected conflict routes to
   contradiction handling (below).
4. **Abstraction step.** Generalization rules produce a higher-level unit from the
   validated inputs, at a defined abstraction level.
5. **Traceability binding.** The new unit is bound to its source Evidence nodes
   (directly, or via the lower-level Knowledge it depends on). Binding is
   mandatory; an unbound unit is not admitted.

The creation of a Knowledge unit is itself recorded (as Evidence of a derivation
event, per RFC-0005), so the derivation is auditable.

### Knowledge structure

Each Knowledge unit includes, at the conceptual level:

- **KnowledgeID** — a unique, stable identifier, never reused.
- **Type** — one of `fact-cluster`, `pattern`, `rule`, `model`, or `constraint`.
- **Source Evidence references** — mandatory references to the Evidence items (and
  lower-level Knowledge units) it derives from. A unit without these is invalid.
- **Abstraction level** — its position on the defined scale (see *Abstraction
  model*).
- **Confidence metadata** — the multi-dimensional Confidence derived from the
  consistency, volume, diversity, and validation history of its Evidence (see
  *Confidence model*).
- **Version identifier** — the unit's version (see *Versioning*).
- **Dependencies** — references to other Knowledge units it builds upon.

### Abstraction model

Abstraction is organized into explicit levels. Each higher level MUST preserve
links to the level(s) below it and, ultimately, to Evidence. **No orphan
abstraction is allowed.**

- **Level 0 — Direct Evidence mapping.** Near-raw facts mapped directly from
  individual Evidence items (the grounded layer).
- **Level 1 — Aggregated patterns.** Patterns identified across multiple Level 0
  facts.
- **Level 2 — Generalized rules.** Rules generalized from Level 1 patterns.
- **Level 3 — System-level models.** Broad models composed from Level 2 rules (and
  lower).

A unit at level *n* depends on units at level *n − 1* or below, transitively
reaching Level 0 and the Evidence beneath it. The abstraction level is explicit so
that the degree of generalization — and the distance from raw Evidence — is always
known.

### Knowledge versioning

- **Evolution through Evidence ingestion.** Knowledge changes as new Evidence is
  ingested and re-derivation occurs.
- **No overwrite; new versions only.** A change produces a new version of the
  Knowledge unit; the prior version is never overwritten or deleted.
- **Old versions remain accessible.** Every version is retained and reachable,
  consistent with append-only **Memory**.
- **Version history reflects Evidence-graph changes.** Each version records the
  Evidence-graph state (the source references) it was derived from, so the reason
  for each version is traceable to Evidence changes.

### Contradiction handling

When Evidence supporting a Knowledge unit conflicts (contradictions detected in
the Evidence graph, RFC-0005):

- **Contradictory Evidence does not delete Knowledge.** Existing Knowledge is
  retained.
- **Competing Knowledge branches are produced.** The conflict yields distinct
  Knowledge branches, each traceable to its own supporting Evidence.
- **Multiple active interpretations may coexist.** The system may hold more than
  one active Knowledge branch simultaneously rather than forcing premature
  collapse.
- **Resolution is external.** Choosing among competing branches is performed by
  the Decision Layer or via escalation (RFC-0004); this layer forms, records, and
  exposes the branches but does not itself resolve them. The resolution outcome is
  recorded as Evidence.

### Knowledge utilization

Knowledge is **advisory**. It is used for:

- **Task routing support** — informing, but not deciding, routing (RFC-0004).
- **Capability selection heuristics** — informing scoring, not overriding hard
  constraints.
- **Context enrichment** — supplying relevant interpretation to a **Context** for
  decisions.
- **Confidence adjustment inputs** — contributing to Confidence assessment.

Knowledge holds **no decision authority** and **does not directly execute
actions**. It cannot select, execute, or complete a Task; those remain with the
control and execution layers, which record their own Decisions and Evidence.

### Confidence model

Knowledge Confidence is **derived**, using the four dimensions of RFC-0005, from:

- **Evidence consistency** — absence of contradiction and strength of supporting
  structure in the Evidence graph;
- **Evidence volume** — the amount of supporting Evidence;
- **Evidence diversity** — the range of independent sources and contexts
  supporting it; and
- **historical validation outcomes** — how the unit has fared in prior
  validations.

No independent "belief" mechanism is permitted: Knowledge Confidence never
originates in the Knowledge layer itself, only in the Evidence beneath it. As in
RFC-0005, a scalar may be computed as a derived projection but the dimensional
detail is retained.

## Data model

No schema is defined (see *Non goals*). Conceptually, Knowledge is a layered,
versioned set of units — grounded (Level 0) and derived (Levels 1–3) — each an
**Entity** with a stable **KnowledgeID**, mandatory Evidence lineage, explicit
abstraction level, derived Confidence, version, and dependencies. Derived
Knowledge is a projection over the authoritative Evidence log and never supersedes
it. Concrete representation is deferred to a later RFC.

## Interfaces

No API or interface is defined (see *Non goals*). Any future interface that
produces or consumes Knowledge MUST preserve the invariants here: mandatory
Evidence lineage, no orphan abstraction, derived-only Confidence, retained
versions, and the advisory (non-authoritative) role of Knowledge.

## Protocol

No wire protocol is defined. The derivation sequence (aggregate → identify →
validate → abstract → bind) is conceptual. Any future protocol carrying Knowledge
between **Nodes** MUST keep Knowledge traceable to Evidence and keep the Evidence
log authoritative over derived Knowledge. Concrete protocol definitions are
deferred to a later RFC.

## Security

- **No detached truth.** Because Knowledge cannot exist without Evidence lineage
  and Confidence is derived only from Evidence, the layer cannot assert
  unsupported conclusions.
- **Advisory, non-executing.** Knowledge holds no decision authority and cannot
  execute actions, so a flawed abstraction cannot directly cause an action; the
  control layer's Decisions and RFC-0001 approval boundary remain in force.
- **Preserved branches.** Competing interpretations are retained rather than
  silently collapsed, preventing suppression of supported alternatives.
- **Auditability.** Every unit, version, and derivation is traceable to Evidence
  and recorded in append-only **Memory**.

Concrete threat models and enforcement mechanisms are out of scope and deferred to
dedicated security RFCs.

## Failure modes

- **Orphan abstraction.** A unit lacking Evidence lineage or lower-level links is
  invalid and is rejected at derivation; it can never be admitted.
- **Stale Knowledge.** When new Evidence changes the graph, affected Knowledge is
  re-derived into new versions; the prior version is retained but its supersession
  is recorded.
- **Unresolved competing branches.** Branches that the Decision Layer has not yet
  resolved are retained and exposed as multiple interpretations rather than
  arbitrarily collapsed.
- **Confidence inflation.** Any attempt to assign Confidence not derived from
  Evidence is forbidden; Confidence without Evidence backing is invalid.

## Testing strategy

- **Lineage completeness.** Every Knowledge unit must resolve, transitively, to
  Evidence; no orphan abstraction.
- **Reproducibility.** Deriving Knowledge from the same Evidence-graph state must
  yield the same units and derived Confidence.
- **Version integrity.** New Evidence must produce new versions without
  overwriting or deleting prior versions; every version must reference the
  Evidence state it was derived from.
- **Branch preservation.** Contradictory Evidence must yield retained competing
  branches, not deletions.
- **Advisory boundary.** Knowledge must never select, execute, or complete a Task
  on its own.
- **Documentation linting.** This document is linted under the repository
  documentation standards in continuous integration.

## Migration strategy

The Knowledge layer evolves without rewriting history. New Knowledge types,
abstraction refinements, and derivation rules are additive and versioned; because
derived Knowledge is a projection over the authoritative Evidence log, it can be
re-derived under improved rules without altering Evidence or deleting prior
Knowledge versions. Superseding a unit is always a new version referencing the
old. This RFC adds beneath RFC-0001 through RFC-0005 and is itself amended only by
a superseding RFC recorded as an ADR.

## Future work

- Specify concrete generalization rules and pattern-identification criteria per
  abstraction level in a dedicated RFC.
- Specify the concrete derivation of the four Confidence dimensions from
  consistency, volume, diversity, and validation history.
- Specify how competing Knowledge branches are represented and surfaced to the
  Decision Layer for resolution.
- Define the concrete representation of Knowledge units and versions in a
  data-model RFC.

## References

- [RFC-0001 — Vision](RFC-0001-vision.md)
- [RFC-0002 — Glossary](RFC-0002-glossary.md)
- [RFC-0003 — Entity and Capability Model](RFC-0003-entity-capability-model.md)
- [RFC-0004 — Task Execution, Routing, and Decision Layer](RFC-0004-task-execution-routing-decision.md)
- [RFC-0005 — Evidence System](RFC-0005-evidence-system.md)
- Repository RFC template: [`docs/templates/rfc.md`](../templates/rfc.md)
- RFC process and numbering: [`docs/rfc/README.md`](README.md)
- Documentation standards: [`docs/CONVENTIONS.md`](../CONVENTIONS.md)

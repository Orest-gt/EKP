# RFC-0005 — Evidence System

- **Status:** Draft <!-- Draft | Proposed | Accepted | Rejected | Superseded | Withdrawn -->
- **Author:** Orestis Gatos, <orestisgatos@gmail.com>
- **Date:** 2026-07-05
- **Supersedes:** None
- **Superseded by:** None

## Summary

This RFC defines the **Evidence System**, the epistemic backbone of EKP.
**Evidence** (RFC-0002) is the canonical source of truth for all system behavior:
every reasoning, validation, and completion depends on it.

The system is defined as a **hybrid** of two consistent representations that serve
different purposes:

- an **append-only, immutable log** — the authoritative record of every Evidence
  item, in the order it was created; and
- a **derived semantic graph** — an interpretation layer projected from the log,
  used for reasoning, traversal, contradiction detection, confidence propagation,
  and historical trace reconstruction.

The **log is authoritative**; the **graph is derived** and can always be rebuilt
from the log. This RFC specifies what constitutes Evidence, its structure and
lifecycle, how it relates to Tasks, Capabilities, Entities, Decisions, and
Knowledge, how contradictions are detected and preserved, how multi-dimensional
Confidence is derived, and how Evidence gates verification.

It defines architecture only: no code, storage systems, databases, indexing
engines, APIs, or runtime logic.

## Motivation

RFC-0001 established that truth is derived from evidence, not model output;
RFC-0002 defined Evidence as source-traceable and Memory as append-only; RFC-0003
made every Capability execution produce Evidence; RFC-0004 made verification
depend on it. What none of these defined is the **Evidence System itself** — how
Evidence is structured, related, interpreted, and used as the single epistemic
foundation.

Without this, each layer would treat Evidence differently, and the system's
central promise — that any behavior can be explained and reproduced from recorded
evidence — could not be guaranteed. A pure flat log would be authoritative but
poor for reasoning; a pure graph would reason well but lack an immutable ground
truth. The hybrid model provides both: an immutable ground truth and a derived
interpretation layer that never becomes the source of truth.

## Goals

- Define what constitutes **Evidence**, how it is created, and how it is
  structured.
- Define the **hybrid** representation: authoritative append-only log plus derived
  semantic graph, and the consistency relationship between them.
- Define the Evidence **lifecycle** with no deletion or overwrite.
- Define the **relationship model** linking Evidence to Tasks, Capabilities,
  Entities, Decisions, and Knowledge as a directed graph of causality.
- Define **contradiction handling** that preserves all conflicting states and
  records contradictions as new Evidence.
- Define the **multi-dimensional Confidence** derived from Evidence.
- Define the **verification model** by which Evidence gates Task completion.

## Non goals

- No storage system, database, indexing engine, API, or runtime is defined.
- No concrete confidence formula, graph engine, or serialization format is
  mandated; this RFC defines the model and its invariants.
- No agent or autonomous reasoning entity is introduced.
- The Evidence System is **not** simplified to a flat log; the derived graph is a
  mandatory component.
- No Glossary or prior-RFC term is redefined; this RFC refines the open aspects
  of Evidence and Confidence within their existing definitions.

## Architecture

### Consistency with prior RFCs

This RFC builds directly on established terms and rules: **Evidence**,
**Confidence**, **Knowledge**, **Decision**, **Task**, **Capability**, **Entity**,
**Node**, **State**, **Memory** (RFC-0002); the mandatory
execution-produces-Evidence invariant (RFC-0003); and the verification loop and
escalation model (RFC-0004). Two refinements are made strictly within existing
definitions:

- RFC-0002 defined **Confidence** as multi-dimensional but left the dimensions
  open; this RFC fixes the four dimensions used for evidence-derived Confidence.
- RFC-0004 deferred the mechanics of contradiction detection and completion
  justification to the Evidence System; this RFC supplies them.

The append-only **log** is the concrete expression of RFC-0002 **Memory** for
Evidence; the **graph** is a derived projection and never supersedes Memory as the
source of truth.

### Hybrid model: authoritative log and derived graph

- **Append-only immutable log (authoritative).** Every Evidence item is appended
  to an ordered, immutable log. Once written, an item is never modified or
  removed. The log is the single source of truth; any question about what the
  system knows is answered, ultimately, from the log.
- **Derived semantic graph (interpretation).** The graph is projected from the
  log: its nodes are Evidence items and its edges are the causal and logical
  relationships between them. The graph is an interpretation layer for reasoning
  and traversal. It holds no truth that is not already in the log and can be
  discarded and rebuilt from the log at any time.
- **Consistency requirement.** The graph MUST be a faithful projection of the
  log: every graph node corresponds to a logged Evidence item, and every edge is
  justified by relationships recorded in the log. The graph may lag the log
  (while being derived) but must never contradict it or contain nodes or edges
  without a logged basis.

### Definition of Evidence

An **Evidence** item is a structured, immutable record of exactly one event of
one of the following kinds:

- an **execution** event (a Capability execution, per RFC-0003);
- a **decision** event (a Decision made in the control layer, per RFC-0004);
- a **validation** event (a verification or validation check); or
- a **failure** event (any recorded failure, per RFC-0004).

Each Evidence item MUST be:

- **traceable** to its origin;
- **timestamped** (conceptually — associated with its position in the ordered
  log);
- **linked to its source Context** (RFC-0002);
- **linked to the producing Capability**, where applicable; and
- **linked to the Task**, where applicable.

### Evidence structure

Each Evidence entry includes, at the conceptual level, the following fields:

- **EvidenceID** — a unique, stable identifier, never reused.
- **Type** — one of `execution`, `decision`, `validation`, or `failure`.
- **Source** — the producing **Capability**, **Task**, and/or **Entity**
  (**Node**).
- **Input Context** — the **Context** and inputs the event consumed.
- **Output Result** — what the event produced or recorded.
- **Confidence metadata** — the multi-dimensional **Confidence** associated with
  the item (see *Confidence model*).
- **References to related Evidence** — links to other Evidence items (causal or
  logical), if any.
- **Immutability constraint** — the item is fixed at creation; no field may be
  modified afterward.

No field of a written Evidence item may change. A correction or update is always a
**new** Evidence item that references the item it supersedes.

### Evidence lifecycle

An Evidence item's **content** is immutable; its lifecycle is expressed as
appended **State** transitions *about* the item (RFC-0002), not as edits to it.
The stages are:

1. **CREATED** — the item is instantiated and appended to the log, immutable from
   this moment.
2. **LINKED** — the item is projected into the derived graph and its relationships
   to other Evidence are established as edges.
3. **VALIDATED** — the item is checked against existing **Knowledge** and
   **Evidence**; the validation is itself recorded as a `validation` Evidence item.
4. **ARCHIVED** — the item is logically retained for the long term. It remains
   fully present and reachable.

No Evidence can be deleted or overwritten at any stage. `ARCHIVED` is a logical
status, not a removal.

### Relationship model

Evidence connects to the rest of the system, forming a **directed graph of
causality**:

- **Evidence → Task** — execution traceability: which Task an item arose under.
- **Evidence → Capability** — execution provenance: which Capability version (and
  realizing Skill version) produced it.
- **Evidence → Entity (Node)** — structural origin: where it was produced.
- **Evidence → Decision** — selection justification: the Evidence a Decision
  referenced, and the Decision recorded as Evidence in turn.
- **Evidence → Knowledge** — the derived abstraction layer: **Knowledge**
  (RFC-0002) is derived from Evidence and remains linked to the Evidence that
  justifies it.

These links are directed and recorded, so causality can be traversed in either
direction: from a conclusion back to its grounding Evidence, or from an item
forward to what it justified.

### Evidence graph model

The conceptual graph is defined as:

- **Nodes** — Evidence items.
- **Edges** — causal or logical relationships between items (for example
  "supports", "refutes", "supersedes", "derived-from", "produced-by").

The graph is **derived, not primary**. It is used for:

- **reasoning** — traversing relationships among Evidence;
- **contradiction detection** — comparing conflicting nodes;
- **confidence propagation** — deriving and updating Confidence across related
  nodes; and
- **historical trace reconstruction** — rebuilding the causal history of any
  outcome.

Because the graph is a projection of the log, it is always reproducible: given the
same log, the same graph is derived.

### Contradiction handling

Contradictions are detected and preserved, never erased:

- **Detection** occurs by comparing conflicting Evidence nodes in the graph (for
  example two items whose results are mutually exclusive, or a `refutes` edge
  between items).
- **No deletion.** Neither conflicting item is removed or altered.
- **Contradictions are recorded as new Evidence.** A detected contradiction is
  itself written as a new (typically `validation` or `failure`) Evidence item that
  references the conflicting nodes.
- **All conflicting states are preserved.** The system retains every conflicting
  item so the disagreement remains inspectable.
- **Resolution is external.** The Evidence System detects and records
  contradictions but does not resolve them; resolution is performed by the
  Decision Layer or via escalation (RFC-0004), whose outcome is, in turn, recorded
  as Evidence.

### Confidence model

Evidence supports **multi-dimensional Confidence** (RFC-0002). For evidence-derived
Confidence, four dimensions are defined:

- `truth_confidence` — support that the item's asserted result holds.
- `source_confidence` — reliability of the item's source.
- `reasoning_confidence` — soundness of the reasoning path linking supporting
  Evidence to the result.
- `execution_confidence` — reliability of the execution that produced the item.

Confidence is **derived**, not asserted, from:

- the number of supporting **Evidence** nodes;
- the consistency of the surrounding graph structure (absence of contradiction,
  strength of supporting edges); and
- the item's validation history.

No single scalar confidence value is used as the basis of record. A scalar may be
computed for a specific purpose, but only as a derived projection of these
dimensions, and the dimensional detail is always retained.

### Verification model

Evidence is the basis of verification (RFC-0004):

- **All Task completions require Evidence validation.** No Task reaches
  `COMPLETED` without passing verification grounded in Evidence.
- **Cross-referencing against the graph.** The Evidence backing a completion is
  cross-referenced against the existing graph to confirm it is well-formed,
  traceable, and free of unresolved contradiction with established **Knowledge**.
- **No completion without Evidence-backed justification.** A completion that
  cannot be justified by referenced Evidence is invalid and is rejected or
  escalated.

## Data model

No schema is defined (see *Non goals*). Conceptually the model comprises two
consistent representations of the same facts: the authoritative append-only
**log** of Evidence items (the concrete form of **Memory** for Evidence) and the
**derived graph** projected from it. Every item is an **Entity** with a stable
**EvidenceID** and explicit lifecycle **State**. Concrete representation,
serialization, and any indexing are out of scope and deferred to a later RFC.

## Interfaces

No API or interface is defined (see *Non goals*). Any future interface that reads
or appends Evidence MUST preserve the invariants here: append-only immutability,
mandatory source traceability, multi-dimensional Confidence, and the log's
authority over the derived graph.

## Protocol

No wire protocol is defined. The creation-then-linking-then-validation flow is a
conceptual sequence: an Evidence item is appended to the log (authoritative),
then projected into the graph, then validated (producing further Evidence). Any
future protocol carrying Evidence between **Nodes** MUST keep the log
authoritative and the graph derived, and MUST never allow the graph to diverge
from the log. Concrete protocol definitions are deferred to a later RFC.

## Security

- **Immutability and non-deletion.** Evidence cannot be modified or deleted; the
  historical record cannot be quietly rewritten.
- **Traceability by construction.** Every item references its source, Context,
  Capability, and Task where applicable, so provenance is always recoverable.
- **Authoritative ground truth.** Because the log is authoritative and the graph
  is re-derivable, a compromised or stale graph cannot corrupt truth; the log
  remains the arbiter.
- **Preserved contradictions.** Conflicting Evidence is retained and recorded
  rather than hidden, preventing silent suppression of inconvenient records.

Concrete threat models, authentication, integrity mechanisms, and access control
are out of scope and deferred to dedicated security RFCs.

## Failure modes

- **Log/graph divergence.** If the derived graph disagrees with the log, the log
  prevails and the graph is rebuilt; divergence is a detectable, recorded
  condition, never a source of truth.
- **Unattributed Evidence.** An item lacking required source or Context links is
  invalid by definition (RFC-0002) and is rejected at creation.
- **Unresolved contradiction.** A contradiction with no external resolution is
  retained and recorded; it blocks any completion that depends on the conflicting
  items until resolved via the Decision Layer.
- **Confidence misuse.** Treating a derived scalar as authoritative would hide
  dimensional distinctions; the model forbids scalar-as-record and retains all
  four dimensions.

## Testing strategy

- **Reproducibility.** Rebuilding the graph from the same log must yield the same
  graph; deriving Confidence from the same graph must yield the same dimensional
  values.
- **Log/graph consistency.** Every graph node and edge must have a logged basis;
  no orphan nodes or unjustified edges.
- **Immutability.** No operation may modify or delete an existing Evidence item.
- **Contradiction preservation.** Detected contradictions must be recorded as new
  Evidence with all conflicting items retained.
- **Verification enforcement.** No `COMPLETED` Task without Evidence-backed
  verification.
- **Documentation linting.** This document is linted under the repository
  documentation standards in continuous integration.

## Migration strategy

The Evidence System evolves without ever rewriting history. New Evidence types,
edge types, or confidence-derivation refinements are additive and versioned; the
graph, being derived, can be re-projected under a new interpretation without
altering the authoritative log. Superseding an item is always a new item that
references the old; nothing is deleted. This RFC adds beneath RFC-0001 through
RFC-0004 and is itself amended only by a superseding RFC recorded as an ADR.

## Future work

- Specify the concrete confidence-derivation functions for the four dimensions in
  a dedicated RFC.
- Specify the concrete representation and (conceptual) projection procedure of the
  derived graph.
- Specify edge-type semantics (`supports`, `refutes`, `supersedes`,
  `derived-from`, `produced-by`) in detail.
- Define how **Knowledge** is derived from and kept consistent with the Evidence
  graph in a dedicated RFC.

## References

- [RFC-0001 — Vision](RFC-0001-vision.md)
- [RFC-0002 — Glossary](RFC-0002-glossary.md)
- [RFC-0003 — Entity and Capability Model](RFC-0003-entity-capability-model.md)
- [RFC-0004 — Task Execution, Routing, and Decision Layer](RFC-0004-task-execution-routing-decision.md)
- Repository RFC template: [`docs/templates/rfc.md`](../templates/rfc.md)
- RFC process and numbering: [`docs/rfc/README.md`](README.md)
- Documentation standards: [`docs/CONVENTIONS.md`](../CONVENTIONS.md)

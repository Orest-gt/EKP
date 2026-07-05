# RFC-0004 — Task Execution, Routing, and Decision Layer

- **Status:** Draft <!-- Draft | Proposed | Accepted | Rejected | Superseded | Withdrawn -->
- **Author:** Orestis Gatos, <orestisgatos@gmail.com>
- **Date:** 2026-07-05
- **Supersedes:** None
- **Superseded by:** None

## Summary

This RFC defines the **decision and control layer** of EKP: how a **Task**
(RFC-0002) travels from creation to completion, how it is routed to
**Capabilities** (RFC-0003), how a final selection is decided, how uncertainty
and conflict are escalated, how execution is verified, and how failure is
handled.

It specifies a **hybrid decision model** composed of hard rule-based constraints,
soft scoring-based ranking, and escalation logic. It defines an explicit **Task
lifecycle state machine** with every transition stated, a routing model, a
decision model built on multi-dimensional **Confidence** (RFC-0002), an
escalation model with two destinations (a higher-level orchestration layer, the
**DIR**, and a cross-entity **Task Force**), a mandatory **verification loop**,
and conflict resolution between competing Capabilities.

**No single centralized decision agent exists.** Decisions are the product of
rules, scores, recorded **Evidence**, and — where needed — distributed
escalation. This RFC defines behavior at the architectural level only: no code,
APIs, database schemas, orchestration systems, or runtime logic.

## Motivation

RFC-0003 defined *what* can execute (Entities, Capabilities) and the invariant
that execution produces Evidence, but it deliberately left the **selection**
logic — how a Task chooses among candidate Capabilities — to a later RFC. This is
that RFC. It is the first document that defines how the system **makes choices**.

Making choices is the point at which a long-lived, auditable system is most at
risk of becoming opaque. If selection were delegated to a single, unexplained
authority, the Vision's guarantees (evidence-based reasoning, traceable
decisions, no hidden state, bounded autonomy) would collapse. This RFC therefore
specifies a decision layer that is deterministic where it can be, explicitly
escalated where it cannot, and fully recorded throughout.

## Goals

- Define the complete **Task lifecycle** as an explicit state machine with all
  transitions.
- Define the **routing model**: hard-constraint filtering, multi-factor scoring,
  ranking, selection thresholds, and tie handling.
- Define the **decision model**: multi-dimensional confidence aggregation,
  uncertainty thresholds, conflict detection, and evidence requirements, with
  every Decision referencing Evidence, Context, and Capability metadata.
- Define the **escalation model** and its destinations (DIR and Task Force).
- Define the mandatory **verification loop** that gates completion.
- Define **failure handling** and **conflict resolution** between competing
  Capabilities.
- Keep the layer **deterministic and auditable**, with no centralized decision
  agent and no anthropomorphic reasoning.

## Non goals

- No code, APIs, database schemas, infrastructure tooling, or runtime/
  orchestration systems are implemented.
- No concrete scoring function, threshold value, or ranking algorithm is
  mandated; this RFC defines the model and its constraints, not the numbers.
- No agent, personality, or autonomous decision-maker is introduced. DIR and Task
  Force are structural constructs, not agents.
- No Glossary or prior-RFC term is redefined; this layer is built strictly on
  RFC-0001, RFC-0002, and RFC-0003.

## Architecture

### Consistency with prior RFCs

This layer reuses established terms without change: **Task**, **Capability**,
**Skill**, **Evidence**, **Knowledge**, **Confidence**, **Decision**, **State**,
**Policy**, **Context**, **Node**, **Role**, **Memory** (RFC-0002), and the
Entity/Capability binding and execution model (RFC-0003). In particular:

- Every **selection** made here is a **Decision** (RFC-0002) and therefore
  references the **Evidence** and **Context** on which it rests.
- Every **execution** produces immutable, traceable **Evidence** and every
  **State** transition is appended to **Memory** (RFC-0003).
- Irreversible actions remain subject to the explicit-approval requirement of
  RFC-0001.

### The hybrid decision model

All choices in this layer are made by combining three mechanisms, in order:

1. **Rule-based constraints (hard).** Binding, machine-checkable rules derived
   from **Policy**, Entity type, **Role** scope, and Capability preconditions.
   Hard constraints are pass/fail: a candidate that violates any hard constraint
   is excluded and cannot be reinstated by a high score.
2. **Scoring-based evaluation (soft).** Surviving candidates are ranked by a
   multi-factor score. Scoring never overrides a hard constraint; it only orders
   candidates that have already passed all of them.
3. **Escalation logic.** When scoring cannot yield a confident, unambiguous
   winner — because confidence is below threshold, candidates are effectively
   tied, evidence is contradictory, or execution failed — the choice is
   **escalated** rather than forced.

There is **no centralized decision agent**. The mechanisms above are applied
wherever a decision is required, and escalation targets (DIR, Task Force) apply
the *same* three mechanisms rather than substituting a singular authority.

### Task lifecycle state machine

A Task occupies exactly one explicit **State** at a time. The states are:

`CREATED`, `ROUTING`, `CANDIDATE_CAPABILITIES_SELECTED`, `SCORING`, `SELECTED`,
`EXECUTING`, `EVIDENCE_GENERATED`, `VERIFIED`, `COMPLETED`, `ARCHIVED`, and the
off-path states `FAILED` and `ESCALATED`.

Every transition below is recorded in **Memory** and, where it embodies a choice,
recorded as a **Decision**.

| From | To | Trigger / guard | Effect |
| --- | --- | --- | --- |
| (none) | CREATED | A Task is admitted with an objective and a bounded Context | Task Entity is recorded |
| CREATED | ROUTING | Admission accepted | Routing begins |
| ROUTING | CANDIDATE_CAPABILITIES_SELECTED | At least one Capability passes all hard constraints | Candidate set recorded |
| ROUTING | FAILED | No Capability passes hard constraints (routing failure) | Failure Evidence recorded |
| CANDIDATE_CAPABILITIES_SELECTED | SCORING | Candidate set is non-empty | Scoring begins |
| SCORING | SELECTED | A single candidate exceeds the selection threshold with no unresolved conflict | Selection recorded as a Decision |
| SCORING | ESCALATED | Below-threshold confidence, an unresolved tie, or detected conflict | Escalation Evidence recorded |
| SELECTED | EXECUTING | Preconditions hold and Policy permits (approval obtained if the action is irreversible) | Execution begins |
| SELECTED | ESCALATED | Approval required but not granted, or preconditions no longer hold | Escalation Evidence recorded |
| EXECUTING | EVIDENCE_GENERATED | Execution completes (success or failure) | Immutable, traceable Evidence recorded |
| EVIDENCE_GENERATED | VERIFIED | Verification loop passes | Verification Evidence recorded |
| EVIDENCE_GENERATED | FAILED | Execution produced a failure result | Failure Evidence recorded |
| EVIDENCE_GENERATED | ESCALATED | Verification detects contradiction or insufficient confidence | Escalation Evidence recorded |
| VERIFIED | COMPLETED | Task objective satisfied and completion approved | Completion recorded |
| FAILED | ESCALATED | Failure is recoverable via escalation | Escalation Evidence recorded |
| FAILED | ARCHIVED | Failure is terminal | Terminal record retained |
| ESCALATED | ROUTING | DIR or Task Force returns the Task for re-routing | Re-routing begins |
| ESCALATED | SELECTED | Escalation resolves to a specific Capability selection | Resolving Decision recorded |
| ESCALATED | FAILED | Escalation cannot resolve the Task | Failure Evidence recorded |
| COMPLETED | ARCHIVED | Task record is finalized | Record retained, append-only |

`COMPLETED` is reachable **only** through `VERIFIED`. `ARCHIVED` is terminal; the
Task record is retained permanently (append-only **Memory**), never deleted.

### Routing model

Routing matches a Task to Capabilities exposed by Entities (RFC-0003).

- **Filtering (hard constraints).** A Capability is **excluded** if any of the
  following hold: its type or the exposing Entity's type is incompatible with the
  Task; its **preconditions** are unmet; its **required Evidence** is absent; the
  applicable **Role**/**Policy** does not permit it; or the bound Capability
  version is deprecated or withdrawn. A Capability **qualifies** only if it
  violates no hard constraint.
- **Scoring (multi-factor).** Qualifying candidates are scored across explicit
  factors — for example fit to the Task objective, the multi-dimensional
  **Confidence** associated with the candidate, the strength of available
  supporting **Evidence**, and Capability metadata such as version maturity. No
  factor may silently dominate; the factors considered are recorded.
- **Ranking.** Candidates are ordered by their scores to produce a ranked list.
- **Selection threshold.** A candidate is eligible for selection only if it meets
  a Policy-defined **selection threshold**. If no candidate meets it, the Task is
  escalated rather than forced onto a weak candidate.
- **Tie handling.** When the top candidates are within a Policy-defined margin,
  deterministic tiebreak rules are applied first (for example prefer the higher
  priority Confidence dimension, then the lower-risk candidate, then the more
  mature Capability version). If a genuine tie remains after deterministic
  tiebreaks, the situation is treated as a **conflict** and escalated.

### Decision model

Final selection is the output of the decision model applied to the ranked
candidates:

- **Multi-dimensional confidence aggregation.** The candidate's **Confidence**
  (RFC-0002) is aggregated across its dimensions according to Policy. Aggregation
  preserves the dimensional detail in the recorded Decision; it does not collapse
  Confidence into a single opaque scalar as the basis of record.
- **Uncertainty thresholds.** Policy defines minimum acceptable levels
  (per-dimension and/or aggregate). A candidate whose aggregated Confidence falls
  below the uncertainty threshold cannot be selected and triggers escalation.
- **Conflict detection.** The model detects conflict when two or more candidates
  are effectively equivalent, when candidates would produce mutually exclusive
  outcomes, or when supporting **Evidence** is contradictory. Detected conflict
  triggers conflict resolution (below) and, if unresolved, escalation.
- **Evidence requirements before execution.** Required **Evidence** for the
  chosen Capability must be present before execution. If it is absent, the model
  either spawns a subordinate Task to gather it or escalates; it does not proceed
  on missing Evidence.

Every Decision produced here **references Evidence (where available), Context, and
Capability metadata**, consistent with RFC-0002. A Decision made without the
required references is invalid.

### Escalation model

Escalation is invoked when the hybrid model cannot produce a confident,
unambiguous, permitted choice. Escalation triggers include: aggregated Confidence
below the uncertainty threshold; multiple candidates equally valid after
deterministic tiebreaks; execution failure; and contradictory **Evidence**.

There are two escalation destinations:

- **DIR — a higher-level orchestration and resolution layer.** DIR is a
  structural escalation locus, not an agent and not a centralized decision-maker.
  When a Task is escalated to DIR, DIR applies the **same** hybrid decision model
  over a broader Context (for example a wider candidate set, additional Policy, or
  gathered Evidence) and records its outcome as a **Decision**. DIR can return the
  Task to `ROUTING`, resolve it to a `SELECTED` Capability, convene a Task Force,
  or mark it `FAILED`.
- **Task Force — a cross-entity collaboration unit.** A Task Force is a transient,
  recorded composition of multiple **Nodes** and their **Capabilities**, assembled
  to resolve a Task that no single Capability can satisfy or where cross-entity
  conflict must be reconciled. It is structural and temporary: it is convened,
  produces **Evidence** and a resolving **Decision**, and is disbanded, with its
  formation and dissolution recorded in **Memory**. A Task Force is not a
  standing entity and holds no autonomy beyond the Capabilities its member Nodes
  expose.

Escalation itself is recorded as **Evidence** and moves the Task to `ESCALATED`;
the resolution is recorded as a **Decision**.

### Execution model (conceptual)

Execution follows the RFC-0003 flow: **Task → Capability → Execution → Evidence →
State transition**. This layer adds the guarantees around it:

- Every execution produces **immutable, traceable Evidence**, for success and for
  failure alike.
- Execution **does not modify authoritative system State directly without
  validation**: State transitions that record an outcome are appended, but an
  execution's *result* is not treated as authoritative until the verification loop
  approves it.
- Irreversible actions are not executed without the explicit approval required by
  RFC-0001.

### Verification loop

Verification is a **mandatory** phase between `EVIDENCE_GENERATED` and
`VERIFIED`. No Task may reach `COMPLETED` without passing it. The loop consists of:

1. **Evidence validation.** Confirm the produced **Evidence** is well-formed,
   traceable to the Entity/Capability version/Skill version that produced it, and
   corresponds to the execution.
2. **Confidence recalculation.** Recompute the multi-dimensional **Confidence** of
   the outcome in light of the produced Evidence.
3. **Contradiction detection against existing Knowledge.** Check the outcome
   against established **Knowledge** (RFC-0002). A contradiction sends the Task to
   `ESCALATED` (or `FAILED`) rather than `VERIFIED`.
4. **Approval or rejection of completion.** Per **Policy**, the completion is
   approved (to `VERIFIED`) or rejected (to `FAILED`/`ESCALATED`).

The verification loop may iterate — for example, recalculated Confidence may
require additional Evidence, spawning a subordinate Task — but completion is gated
until validation, contradiction-checking, and approval all pass.

### Conflict resolution between competing Capabilities

When multiple Capabilities compete for the same Task, resolution proceeds
deterministically before any escalation:

1. **Hard constraints** remove all non-qualifying candidates.
2. **Scoring and ranking** order the survivors.
3. **Deterministic tiebreaks** (fixed, Policy-defined ordering) attempt to select
   a unique winner.
4. **Contradiction handling.** If the competition arises from contradictory
   **Evidence**, the contradiction is recorded and the Task is escalated for
   resolution rather than resolved by preference.
5. **Escalation.** Only if steps 1–4 do not yield a unique, permitted, sufficiently
   confident winner is the conflict escalated to DIR or a Task Force.

Because steps 1–3 are deterministic and recorded, identical inputs, Evidence, and
Policy versions yield identical resolutions.

## Data model

No schema is defined (see *Non goals*). Conceptually this layer introduces only
records already grounded in prior RFCs: the Task's **State** and its transition
history; **Decision** records for selection, escalation, and resolution;
**Evidence** for every execution, failure, and escalation; and the transient
composition record of a Task Force. Each is an **Entity** in append-only
**Memory**. Concrete representation is deferred to a later RFC.

## Interfaces

No API or interface is defined (see *Non goals*). The decision layer operates over
the **Capability contract** defined in RFC-0003 (inputs, outputs, pre/
postconditions, required Evidence, Confidence output). Any future interface must
preserve the guarantees here: recorded Decisions, mandatory Evidence, and the
verification gate before completion.

## Protocol

The lifecycle state machine and escalation flow are a conceptual interaction
sequence, not a wire protocol. Any future protocol that carries a Task through
routing, selection, execution, verification, and escalation between **Nodes** MUST
preserve the state machine's ordering and guards, the recording of selections as
**Decisions**, and the verification gate. Concrete protocol definitions are
deferred to a later RFC.

## Security

- **No central authority.** The absence of a centralized decision agent removes a
  single point of unexplained control; decisions are rule-, score-, and
  evidence-driven and are recorded.
- **Policy at every choice point.** Hard constraints, selection thresholds,
  uncertainty thresholds, and completion approval are all governed by **Policy**;
  no Task can be routed, selected, executed, or completed outside Policy bounds.
- **Approval for irreversible actions.** The explicit-approval requirement of
  RFC-0001 gates any irreversible action prior to `EXECUTING`.
- **Auditability by construction.** Every state transition, Decision, escalation,
  and execution is recorded in append-only **Memory**, so any completion can be
  explained end to end.

Concrete threat models and enforcement mechanisms are out of scope and deferred to
dedicated security RFCs.

## Failure modes

Each failure category generates **Evidence**, triggers an explicit **State**
transition, and may escalate:

- **Execution failure.** A Capability fails during execution. Records failure
  Evidence, transitions `EXECUTING → EVIDENCE_GENERATED → FAILED`, and may
  escalate for retry via an alternative Capability.
- **Routing failure.** No Capability passes hard constraints. Records failure
  Evidence, transitions `ROUTING → FAILED`, and typically escalates to DIR to
  widen the candidate set or convene a Task Force.
- **Insufficient capability match.** Candidates qualify but none meets the
  selection or uncertainty threshold. Transitions `SCORING → ESCALATED`.
- **Contradictory evidence.** Detected during decision-making or verification.
  Records the contradiction as Evidence and escalates (`SCORING → ESCALATED` or
  `EVIDENCE_GENERATED → ESCALATED`) rather than choosing by preference.

In all cases the failure is a first-class, recorded outcome, not a silent drop.

## Testing strategy

- **Determinism.** Identical Task, Context, Evidence, and Policy/version inputs
  must produce identical routing, scoring, tiebreaks, and (non-escalated)
  decisions — checkable by replay against recorded Evidence.
- **Auditability.** Any `COMPLETED` Task must be fully explainable from its
  recorded state transitions, Decisions, and Evidence.
- **State-machine conformance.** Transitions must follow the defined machine;
  `COMPLETED` must be unreachable without `VERIFIED`.
- **Verification enforcement.** The mandatory verification loop must reject
  completions that fail Evidence validation, confidence thresholds, or
  contradiction checks.
- **Documentation linting.** This document is linted under the repository
  documentation standards in continuous integration.

## Migration strategy

The decision layer itself evolves under versioned **Policy** and versioned
**Capabilities** (RFC-0003). Routing factors, thresholds, and tiebreak orderings
are Policy-governed and versioned; changing them is a new Policy version, and the
Policy version in force is recorded with each Decision so past decisions remain
reproducible. Consistent with append-only **Memory**, superseded Policies and the
decisions made under them are retained, never overwritten. This RFC adds beneath
RFC-0001, RFC-0002, and RFC-0003 and is itself amended only by a superseding RFC
recorded as an ADR.

## Future work

- Specify concrete scoring factors, aggregation methods, and threshold semantics
  for the decision model in a dedicated RFC.
- Specify the DIR orchestration layer and Task Force formation criteria in
  detail, including their own Policy governance.
- Specify the subordinate-Task mechanism used to gather missing required
  **Evidence**.
- Define the concrete representation of Task state, Decision, and escalation
  records in a data-model RFC.

## References

- [RFC-0001 — Vision](RFC-0001-vision.md)
- [RFC-0002 — Glossary](RFC-0002-glossary.md)
- [RFC-0003 — Entity and Capability Model](RFC-0003-entity-capability-model.md)
- Repository RFC template: [`docs/templates/rfc.md`](../templates/rfc.md)
- RFC process and numbering: [`docs/rfc/README.md`](README.md)
- Documentation standards: [`docs/CONVENTIONS.md`](../CONVENTIONS.md)

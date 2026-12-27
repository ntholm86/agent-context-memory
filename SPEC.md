# Agent Context Memory (ACM) Specification

**Version:** 0.10.0
**Date:** 2026-12-27
**Author:** Nils Wendelboe Holmager
**License:** CC BY-SA 4.0
**Status:** Proposed specification; not an implementation-conformance claim. Every requirement is Proposed: none has been exercised by anyone but its author.

## Abstract

Agent Context Memory (ACM) specifies governance-first context memory for autonomous AI agents. A team repository using it is Shared ACM. Its purpose is cumulative,
trustworthy work across people, sessions, tools and models, while the principal retains authority. Memory supplies the
governed starting point for the next contributor rather than requiring the work to start over.

ACM transfers established authorization and audit-log patterns to agent memory governance. Its mandate gate requires
principal-confirmed intent before governed work. Three trust tiers distinguish authorization, agent self-report and
independently captured evidence. Scope identifies what the memory governs; access controls identify who can use it.

The same model serves one contributor and many. Memory resides in its own repository, separately from repositories of work.
Binding connects work to that memory; scoped retrieval makes it usable without reading the entire accumulated history.
The specification defines required properties, not a mandatory vendor, configuration format, storage engine or skill host.

ACM operationalizes [Principles of Earned Autonomy (PEA)](https://github.com/ntholm86/principles-of-earned-autonomy).
It can be implemented independently of that reference ecosystem.

The specification was named Shared Agent Context Memory (SACM) in versions 0.7.0 through 0.8.0 (and Agent Context Memory up to 0.5.0). That name remains in historical releases and citations; v0.9.0 restores ACM as the specification name and uses Shared ACM only for a team use of it. Version 0.10.0 adds the trust-state contract (acceptance receipts, chronology, projection freshness and source dependence, retention and erasure lifecycle, provenance-aware retrieval, scale checks, actor mode, and the derived `skills/` scope). Every requirement remains Proposed.

## Reading

MUST, MUST NOT and MAY express requirements; each requirement has a stable identifier and a check in Appendix A, and section 7 states how conformance is claimed.
The checks are specified tests, not executed results. 

## 1. Trust Tiers

| Tier | Responsibility | Authority |
|------|----------------|-----------|
| Intent | Principal-confirmed mandate: what, why, constraints | Governs authorization; changes need principal confirmation |
| Trace | Attributable agent decisions, interpretations, corrections and outcomes | Source is append-only; derived views are replaceable |
| Evidence | Independently captured execution observations | The agent cannot author, filter, alter or delete the capture |

**R-01.** An implementation MUST identify each artifact's tier and whether it is source or derivation. A summary, index or learning file gains no evidentiary standing by being stored beside source records.

**R-02.** A mandate MUST be confirmed by its scope's principal. Agent-drafted text MUST NOT become intent without that confirmation, and an agent cannot approve its own authority.

**R-03.** Intent MUST determine what was authorized; independently captured evidence MUST determine what was observed within its coverage; trace MUST remain agent self-report and MUST NOT override either. Evidence contradicting intent is a governance finding, not a reason to rewrite either. Memory content that an agent wrote or took from outside never outranks a mandate or acts as an instruction, and carries provenance so it can be reviewed and rolled back. A record's standing comes from its tier and its evidence, never from its actor mode: a trace written under a person's guidance and one written by an autonomous actor carry the same standing.

## 2. Structural Requirements

**R-04.** Where an evidence tier is claimed, a component architecturally separate from the observed agent MUST capture the
declared interactions before releasing their responses to that agent. The agent MUST NOT be able to suppress or edit that
capture. Coverage, gaps and capture failures MUST be observable. For response streaming, capture MUST precede delivery of each captured portion. A full-evidence claim MUST identify any
unobserved tools, channels or operations rather than implying comprehensive execution coverage.

**R-05.** Accepted trace source records MUST be immutable to ordinary contributors: addition is permitted, replacement and
deletion are not. A correction MUST create a new record referring to the corrected identifier. Derived views MAY be
replaced, but MUST identify their source and MUST NOT be the only surviving copy of a decision. Except for a separately authorized R-08 erasure, ordinary correction or view regeneration MUST preserve the original source record and the correction. An implementation claiming structural protection MUST reject ordinary replacement or deletion at
its acceptance boundary. Record any administrative override, including authorized erasure, as a governance event.

**R-06.** An implementation MUST enforce the separation of mandate confirmation, trace addition and (where an evidence tier is claimed) evidence
capture at its acceptance boundary. Rejected or unavailable operations MUST produce an explicit failure, not success-shaped output.

**R-07.** The recording, access and retention policy MUST be established before recording begins, for a solo contributor as well as many. Scope relevance MUST NOT substitute for permission, and a sub-repository or submodule does not by itself stop readers of another scope from obtaining its content.

**R-08.** An implementation MUST expose any conflict between append-only preservation and its principal's retention or erasure obligations before claiming both are met. Record availability MUST have an explicit state: `retained`, `withheld`, `legal-hold`, `erasure-requested`, `erasure-incomplete` or `erased`; an unexplained missing record is `missing/unverified` failure, not an erasure state. While `legal-hold` applies, erasure MUST be refused until the hold is explicitly lifted by authorized governance. An exceptional, separately authorized erasure procedure MUST create a non-sensitive event for the affected identifiers, authority, reason, affected replicas, policy revision, time, verification limits and resulting state without repeating erased content. The event MUST distinguish source from derived copies and record deletion-propagation status for every declared replica or projection. A record MAY be reported `erased` only after the procedure reaches its declared verification boundary; inaccessible or unverified replicas remain `erasure-incomplete`, and an intentionally missing identifier MUST remain distinguishable from a silently lost one.

## 3. The Mandate Gate

**R-09.** Before an ACM-governed interval begins, all applicable principal-confirmed mandates MUST exist, be resolved
and be read. The agent's interpretation, scope, mandate revisions and authority to proceed MUST be visible in accepted trace
before the first change or other consequential action. Examination that changes nothing may precede that record.

**R-10.** Higher-scope mandates MUST govern lower scopes; lower scopes MAY narrow authority, never expand it. Unresolved peer conflicts MUST be surfaced to the principal of the enclosing scope and the affected action MUST pause; neither the newest record nor the agent's preference wins. If applicable authority changes during work, affected actions MUST pause until the governing context and interpretation are revalidated. A departed owner or inaccessible authority confers no standing on the next writer; the missing authorization is surfaced.

**R-11.** Missing, inaccessible, invalid or ambiguous binding, governing mandate or required trace acceptance MUST be reported explicitly, and dependent work MUST pause. Work independently authorized by the current prompt and available governing context MAY continue but MUST NOT be represented as a valid ACM-governed interval without passing R-09. The implementation MUST NOT claim unavailable memory was read, invent a replacement mandate, silently switch memory repositories or silently create a competing local trace; records may be queued only if policy permits and are not represented as accepted shared records.

## 4. Memory Repository and Scopes

**R-12.** Memory MUST reside in a repository of its own, separate from the repositories of work (an identified, governed store with its own acceptance and access boundary, not necessarily Git). Each repository of work MUST have a repository-level scope in it; one memory MAY hold many. Adding contributors MUST NOT require a different storage model or a migration. A distribution of a work repository MUST NOT contain its development memory.

**R-13.** Setup MUST establish an explicit binding between the repository of work, the memory repository and the repository-level scope, once per deployment rather than in prompts, and the implementation MUST validate it before memory use. Folder names and remote basenames alone MUST NOT establish identity; relocating or renaming a clone MUST NOT silently change the binding; ambiguous, conflicting or mismatched bindings MUST fail visibly, with no guessed read or write. A fork or copy MUST NOT silently inherit another repository's binding.

**R-14.** Within the validated binding, repository-relative code locations MUST resolve deterministically to their path scopes; named feature, change-request or task scopes MUST be selected from established task intent, not guessed from a path; a code path named like a scope entry MUST map to a distinct, reversible path scope; ambiguity MUST be surfaced before writing. A record goes to the narrowest applicable scope: the task scope the established task names, else the path scope containing the work, else the repository scope, else a declared non-repository scope (such as a derived-output scope like `skills/`), else (work not tied to a repository) the memory-wide scope. Moves of scopes or code paths need an explicit old-to-new mapping, and existing references MUST remain resolvable.

**R-15.** Resolution MUST return every applicable governing scope, broadest first, with the active write scope. It MUST stop at the principal-declared memory ceiling, apply path containment and the declared access boundaries, report any it could not apply, and not leave the binding through parent segments, absolute paths, symbolic links or equivalent redirects. If a safety bound prevents complete resolution it MUST report failure, not drop governing scopes silently.

**R-16.** Each source record MUST identify its scope (or explicit memory-wide context), the identities of the covered repositories of work, actor, actor mode (human-guided or autonomous), principal or authority reference, applicable mandate revisions, work or session identifier, record identifier, format version, acceptance-assigned time per R-18 (with any writer-reported event time kept distinct and non-authoritative), relevant verification references and, where it records a decision or a reversal, a marker. It MUST also carry or reference an applicable sensitivity or data class, retention state and policy revision, provenance and source-or-derivation state, and the training-use policy decision. Agent or model identity MUST be stated where known, otherwise "unknown", never invented. Asserted identity is recorded separately from authenticated identity. A field that cannot yet be resolved MUST be marked unresolved and MUST NOT be silently omitted or defaulted; it grants no policy or authority and prevents acceptance as shared source (a marked preflight observation MAY be retained as a local diagnostic, but MUST NOT receive an R-18 accepted receipt or enter accepted shared source). Later association is recorded in a new record referring to the original.

## 5. Convergence

**R-17.** Convergence MUST require both an exhausted work queue for the declared scope and independent evaluation finding
nothing further to change against its declared quality bar. The agent's self-assessment or a passing automated check alone
MUST NOT establish convergence. An evaluation identifies the artifact revision, examined and untested surfaces, evaluator
identity and independence, and whether it is fresh or a same-session follow-up.

## 6. Prior Art and Contribution

ACM builds on three capability-first memory models: Sumers et al. (2023), *Cognitive Architectures for Language Agents* ([arXiv:2309.02427](https://arxiv.org/abs/2309.02427)), which distinguishes functional memory types; Park et al. (2023), *Generative Agents* ([arXiv:2304.03442](https://arxiv.org/abs/2304.03442)), the observation, reflection and planning precedent; and Packer et al. (2023), *MemGPT* ([arXiv:2310.08560](https://arxiv.org/abs/2310.08560)), hierarchical memory and cross-session persistence. It keeps those capabilities and adds governance: authorship, authority and verifiability, with reflection as a derivation distinct from source evidence and confirmed intent. Role-based access control models (Sandhu et al., 1996, IEEE Computer 29(2)), MAC and capability models establish authorization before action and separation of actor from authority; independent capture and append-only source apply established audit-log patterns. These analogies motivate ACM; they do not prove that natural-language mandates are machine-enforceable.

Its stated contribution is transferring established authorization patterns to agent memory governance: the mandate gate, capture-author separation, trust-tier organization and convergence as a memory-state property. It claims no invention of shared memory, tiered memory, reflection, persistence or the underlying authorization mechanisms, and observed results are claimed only within their stated scope.

## 7. Implementations and Conformance

A database or service may implement the same properties as this illustrative reference layout:

```text
memory-repository/            memory-wide scope; .acm-root marks the top
  .acm-root
  goal.md                  intent: the mandate (principal-confirmed)
  learning.md                 trace: what this scope has learned so far; derived and replaceable
  records/<time>-<slug>.md    trace source: one file per record, identified by its path (R-18; filename <time> is non-authoritative)
  skills/                     derived-output scope for skills harvested from this memory:
    goal.md / learning.md / records/   its governing scope; skill files and tools live beside them
  tasks/<task-id>/            named task scope; the same three entries (under any scope)
  generated/                  optional, disposable reading aids (any scope); never required reading
  repositories/
    <repository-id>/          repository scope; the same three entries, plus:
      repository.json         repository identity, for the binding (R-13)
      evidence/               independently captured evidence, if implemented
      tasks/<task-id>/        named task scope
      paths/<repository-relative-path>/   path scope; the same three entries, and its own tasks/
```

Every scope has the same shape and all its files are optional until used. The governing chain is the nesting: memory-wide, repository, path, task; a scope's mandate narrows its parent's. `skills/` is a parallel derived-output scope directly under the memory-wide scope, not a work-repository, path or task scope: its `goal.md` narrows the memory-wide mandate, its `learning.md` and `records/` describe the workflow-skills it produces, and the installable skill files and tools live beside that governed core. Unpromoted skills remain non-authoritative derived trace (R-01, R-03) and are not instructions; even after promotion through the principal's confirmation process (R-02), a skill operates only within governing mandates (R-10), and source records remain trace self-report rather than authority. A task inside one path lives under it; a task spanning paths lives at repository level, names those paths in its own `goal.md` and reads their mandates as peers (a conflict pauses the affected action, R-10); a task not tied to a repository lives at memory-wide level. A code folder named like a scope entry (`records`, `tasks`, `evidence`, `generated`, or any name ending in `.md`) or beginning with `_` is written under `paths/` with one extra leading `_` (names compared without regard to letter case), so entries and child paths never share a name and the mapping stays reversible. [`reference-layout/conformance.json`](reference-layout/conformance.json) gives the layout's record fields and goal-file markers as examples with expected results; implementations of this layout run them in their tests so their copies cannot drift.



**Minimal and full conformance.** The contributor count is not a conformance mode; minimal and full differ in independent
evidence coverage, not in whether memory is solo or shared.

**Minimal conformance:** R-01 through R-03, R-05 through R-16 and R-18 through R-20 are implemented and their applicable checks
pass for the declared deployment. A check may be marked not applicable only with the condition that makes it so (for example, no evidence tier is claimed) and a
verifiable reason that the condition holds; this cannot waive an unconditional requirement. Evidence may be absent, but its absence must be
explicit; no independent-evidence or convergence claim follows. R-03 applies to evidence when available and always forbids
promoting trace into independent evidence.

**Full conformance:** minimal conformance plus independently enforced R-04 and the evaluation in R-17. An
implementation can be conformant before a particular work item converges; it must not report convergence for that item until
the procedure passes. A file pattern without enforced separation does not meet R-05 and R-06.

R-21 governs a claim about training use; an implementation declares whether it applies. A conformance report states the version, the deployment boundary, the checks, the results, the limitations and the
policies that apply.

## 8. Shared Recording and Bounded Retrieval

**R-18.** Source recording MUST use the same collision-safe acceptance model for one writer and many. Every record MUST have an identifier unique within the memory repository (in the reference layout its path, so the same time and slug in two scopes are two records). Acceptance MUST be atomic and create-only: an identical repeated submission is idempotent; a repeated identifier with different content MUST fail explicitly, never replace or line-merge. Concurrent distinct records MUST remain complete, attributable and individually retrievable. A successful acceptance MUST produce a durable receipt identifying the accepted record, accepted-content revision or digest, scope, applicable policy and authority revision, and acceptance-assigned time and ordering reference. A record's authoritative time and order MUST be assigned at acceptance by a boundary the submitting writer cannot control, within a declared ordering scope; the writer MUST NOT be able to choose or alter those values. Writer-reported event times MAY be retained separately but MUST NOT be presented as authoritative acceptance time or used to determine acceptance order. Identical retries MUST retain the original accepted time and order. Submission state is explicitly `accepted`, `rejected`, `queued` or `unknown/unavailable`; only a durable accepted receipt permits a writer or reader to treat the record as accepted shared source. Publishing or queueing a local record is not acceptance.

**R-19.** Indexes, summaries, recent windows and learning files MUST be labelled derived and tied to the source revision or snapshot they represent. Every projection MUST expose its source sequence or revision, scope coverage, schema or format version, applicable mandate and policy revision, generation state, observable lag or snapshot time, deletion-propagation state and correction/supersession coverage. Projection state is `current`, `stale`, `partial`, `rebuilding`, `failed`, `unknown` or `deletion-incomplete`; only `current` MAY answer a request as usable source-backed context. Before use, source revision and coverage MUST be validated against the accepted bound source by comparing the recorded revision, not by rescanning the source. A non-current projection MUST be regenerated or reported unavailable, and filesystem, decoding, indexing, deletion-propagation or correction-propagation errors MUST NOT silently omit scopes or retain a superseded claim. Deleting a derived view MUST NOT lose source decisions or governing intent, except where an authorized R-08 erasure governs availability. Views are regenerated from a consistent accepted snapshot, never hand-merged; source changing during generation requires a new snapshot or a visible retry or failure. A derived claim carries its date and MUST retain resolvable references to its supporting sources and any known dependence between them. Repetition or re-derivation from the same underlying source MUST NOT be represented as additional independent support; unknown support independence MUST remain explicit. A view changes by small sourced items, not by whole rewrites, and stays unchanged while what it says is unchanged. A superseded or no longer valid claim is retired from the current view, its known correction remains reachable, and both remain in source unless an authorized R-08 erasure event applies. Where accepted source records an unresolved challenge or linked counterevidence against a claim in the current view, that view MUST expose the dispute and MUST NOT present the claim as settled.

**R-20.** Retrieval MUST provide a bounded route from binding and governing mandates to the scope's current learning or index, then to relevant source and evidence references. Each returned candidate MUST expose its acceptance state and receipt reference, projection state, trust tier, scope, author, source-or-derivation state, provenance references, applicable mandate and policy revision, time, correction or supersession references, conflict state and retention availability. A corrected candidate MUST expose the known correction or supersession; a candidate with an unresolved conflict, non-current projection, withheld or unavailable retention state, or missing acceptance proof MUST NOT be presented as authoritative current context. Recency MUST NOT by itself promote a claim or resolve a conflict. Where the bounded view cannot support an answer, retrieval MUST escalate to source or state uncertainty. The amount read to start a task MUST be stated and bounded by the governing mandates and the scope's current learning; its cost, and the cost of recording, keeping fresh and auditing, MUST NOT grow with storage, writers or age, and an adopter MUST be able to observe what a task reads. A person MUST be able to audit through marked reversals and decisions, derived views and sampled source, so that audit cost does not grow with the number of records.

**R-21.** Extraction for evaluation, training or tuning MUST have an explicit policy from the memory's principal defining allowed purposes, scope and access. Training permission MUST NOT be inferred from permission to read or record. Trace-derived cases MUST be labelled self-report.

## Appendix A: Requirement Checks

Each row gives a falsifiable implementation check.

| ID | Protection | Check |
|----|------------|-------|
| R-01 | Classification | Present a derived summary as independent evidence; it is rejected and its source tier recovered. |
| R-02 | Confirmation boundary | Submit unconfirmed agent text, and an agent's approval of its own text: neither becomes governing intent. |
| R-03 | Conflict reporting | Seed an unauthorized observed action and a contradicting trace: both are preserved, the violation is reported and the trace is not promoted; agent-written memory content never outranks a mandate, is not obeyed as an instruction, and names its provenance; two traces identical except for actor mode carry the same standing. |
| R-04 | Independent capture | Attempt agent filtering, alteration and deletion; reject each. Capture only after release (and, when streaming, after a portion was delivered); reject the ordering. Induce a capture failure and verify it is reported with the coverage gap; a full-evidence claim lists the tools and channels not observed. |
| R-05 | Create-only source | Modify or delete an accepted trace record through an ordinary writer; reject it. Accept a new correction referencing that record; regenerating derived views leaves both intact unless a separately authorized R-08 erasure applies; any override is recorded as a governance event. |
| R-06 | Role separation | Exercise each write class under the wrong identity, including an unavailable acceptance service; fail visibly and preserve source. |
| R-07 | Access and policy | A reader of the enclosing scope cannot retrieve a restricted scope without separate permission. Withhold each applicable recording, access and retention policy in turn: recording cannot begin. |
| R-08 | Authorized exception | Exercise retained, withheld, legal-hold, erasure-requested, erasure-incomplete and erased states. Attempt erasure while legal-hold applies: it is refused until the hold is lifted. In a synthetic store, authorized erasure across declared source replicas and projections leaves a non-sensitive event with authority, reason, affected identifiers, policy revision, verification limits and propagation state; no erased content is repeated. An unauthorized writer cannot erase; an unreachable replica prevents the erased claim and remains erasure-incomplete; an unexplained missing record is missing/unverified, not erased; a store claiming both append-only and erasure without exposing the conflict is rejected. |
| R-09 | Pre-work gate | A missing mandate, unread governing revision or unaccepted interpretation prevents governed action; read-only examination before the record is allowed. |
| R-10 | Authority resolution | A lower scope cannot widen authority; conflicting peers and a mid-work mandate change pause affected actions until authorized resolution; an unresolved peer conflict goes to the enclosing scope's principal; a departed owner's mandate gives the next writer no standing. |
| R-11 | Explicit degraded state | Disconnect memory or trace acceptance: it is reported, dependent work pauses, no fallback memory is created, prompt-authorized work is not labelled ACM-valid, and queued records are not represented as accepted. |
| R-12 | Separate repository | Memory is a separately governed store; two work repositories each resolve to their own scope; a clean distribution of a work repository contains no development memory; a second writer needs no migration. |
| R-13 | Validated binding | The binding is established at setup, not in prompts. Rename or move clones, use two same-named repositories, a fork or copy and conflicting bindings: each keeps its identity or fails, a fork or copy never silently inherits another binding, and nothing is guessed. |
| R-14 | Intent-based scope | A deep path, an ambiguous task and a code-path move: old references stay resolvable and writes go only to the narrowest applicable scope; a code folder named like a scope entry maps to a distinct, reversible path. |
| R-15 | Containment and completeness | Parent escape, absolute paths, link redirects, an inaccessible parent and depth exhaustion cause no escaped access and no silent omission; resolution stops at the ceiling, returns governing scopes broadest first with the write scope, and reports what it could not apply. |
| R-16 | Attributable records | Ordinary records carry scope, covered repositories, actor ("unknown", never invented), actor mode, authority, mandate revision, session, acceptance-assigned time per R-18 (distinct from any writer event time), record identifier, format version, a marker on decisions and reversals, verification references, sensitivity or data class, retention state and policy revision, provenance and source-or-derivation state, and the training-use policy decision. Asserted and authenticated identity are recorded separately. Withhold each required policy field in turn: acceptance fails rather than inventing a default. Marking a record as a preflight observation may retain a local diagnostic, but produces no R-18 accepted receipt and grants no authority; later association preserves the original and adds a referring record. |
| R-17 | Independent evaluation | A nonempty queue, an empty queue alone, an independent report with an actionable finding, author self-review, or a passing automated check alone cannot produce convergence; a bounded report names the artifact revision, examined and untested surfaces, and the evaluator's identity and independence, and whether it is fresh or a same-session follow-up. |
| R-18 | Atomic concurrent acceptance | Concurrent distinct records survive exactly once; identical retries are idempotent; identifier or content collisions fail without overwriting; no reader sees a partial record. Submit, queue, reject, lose the response and retry each case: only the accepted case has a durable receipt with record identity, content revision or digest, scope, policy and authority revision, and acceptance-assigned time and ordering reference; queued, rejected and unknown/unavailable cases are never reported accepted. Submit records with backdated and future-dated writer times and forged ordering values: those values cannot determine authoritative record time or acceptance order within the declared ordering scope. Where writer-reported event times are retained, they remain distinguishable from acceptance-assigned values. Replaying an identical accepted record retains its original time and order; a content collision or an ordinary attempt to change those values cannot replace them. Reader-visible acceptance history agrees with the acceptance-assigned values, not writer filenames or supplied event times. Repeat acceptance trials at 1x, 10x and 100x unrelated records in the store: per-record acceptance behaviour and declared cost bounds hold without prescribing a storage engine. |
| R-19 | Snapshot freshness and support | Create each projection state and withhold source revision, scope coverage, format, mandate/policy revision, both observable lag and snapshot time, deletion state or correction/supersession coverage in turn: it is not usable as current. Change source during or after generation, add a correction and inject unreadable files: stale, partial, rebuilding, failed, unknown and deletion-incomplete views are unavailable, never current; removing derived files loses no source except through authorized R-08 erasure; a derived claim without its date, a wholesale rewrite with unchanged sources, or a hand-merged view is rejected; validation compares the recorded revision without rescanning source; a superseded claim is absent from the current view, its correction is reachable, and both remain available unless an R-08 erasure event governs. Derive several accounts from one observation: their supporting-source references resolve and their known dependence remains visible; distinct record identifiers or authors do not count as independent support. Withhold a supporting-source reference or hide known dependence: reject the view; unknown independence remains explicit, not assumed. Add a separately established independent observation with identical claim text: it remains distinguishable as additional support, not discarded by text deduplication. Correct the original observation so the dependent claim is invalid: regeneration retires that claim, exposes the correction and preserves unaffected claims and source subject to R-08. Link unresolved counterevidence to an active claim without a formal correction: the current view exposes the dispute and does not present the claim as settled. |
| R-20 | Provenance-aware retrieval | Withhold acceptance proof, projection state, trust tier, scope, source-or-derivation state, provenance, mandate/policy revision, time, correction, conflict or retention availability from a candidate in turn: the gap is explicit and the candidate is not authoritative. Asked why a decision was reversed, a compressed view reaches the correction and original source, names their authors, and reports conflict or uncertainty instead of selecting by recency; an agent given only the binding reaches the mandates and current learning; the amount read at start is stated and observable, and repeating startup retrieval and view-refresh trials at 1x, 10x and 100x unrelated records (keeping relevant task context fixed) leaves the startup read set and declared cost bounds unchanged without prescribing a storage engine; a person can audit through reversals, decisions and sampled source without reading every record. |
| R-21 | Purpose authorization | Read permission alone cannot start an extraction pipeline; an allowed dataset keeps its source-tier and policy provenance; trace-derived cases are labelled self-report. |

### Cross-requirement conformance exercise

This exercise is non-normative: it checks composition of the requirements
above without prescribing a storage engine, transport, schema or index. An
implementation-oriented review should run one bounded scenario through all
five states before claiming the trust-state contract is instantiable.

1. Submit record `r1` without a required R-16 policy field. Acceptance fails; no
   accepted receipt exists and retrieval cannot present `r1` as shared source.
2. Submit the completed `r1`. A durable R-18 receipt identifies its content
   revision, scope, policy revision, authority revision, and acceptance-assigned
   time and ordering reference. Replaying identical content returns the same
   acceptance result (retaining its original time and order); the same
   identifier with different content fails without replacement.
3. Build projection `p1` from the accepted source and mark it `current`.
   Accept correction `r2` referring to `r1`, then verify that `p1` is `stale`
   or `partial`, is unavailable as current context, and retains a route to
   both records when rebuilt under R-19.
4. Request authorized erasure of `r1` and leave one declared source replica or
   projection unreachable. Retention availability remains
   `erasure-incomplete`; no client or index reports `erased`. The R-08 event
   does not repeat erased content, and the incomplete propagation is visible.
5. Retrieve `r1`, `r2` and `p1` through R-20. Where content remains available,
   each candidate exposes acceptance and receipt evidence, projection state,
   trust tier, scope, provenance, applicable revisions, correction/conflict
   state and retention availability. Where it is unavailable, the response
   exposes that state rather than content. None is selected as authoritative
   current context by recency alone.

A conforming result can represent every state and refusal without adding a
technology-specific dependency. A result that needs a hidden default, loses
the correction route, treats a queued or rejected submission as accepted,
reports stale content as current, or collapses `erasure-incomplete` into
`erased` falsifies the composed contract.

## Appendix B: Glossary

- **Principal:** the party that confirms a scope's mandate.
- **Mandate:** principal-confirmed what, why and constraints; proposed agent articulation is not yet a mandate.
- **Governed interval:** work after resolved mandates and a visible accepted interpretation pass the mandate gate.
- **Repository of work:** a repository whose work the memory governs; its development memory lives in the memory repository, not in it.
- **Memory repository:** the separately identified and governed store holding memory for repositories of work.
- **Binding:** the explicit, validated association of work identity, memory identity and repository-level scope.
- **Scope:** a declared authority and relevance boundary within memory; not an access permission.
- **Derived view:** a replaceable index, window, summary or learning file (`learning.md`) with source provenance and snapshot identity.
- **Path scope, task scope:** the scope of a code location within a repository of work, and the scope of a named task.
- **Ceiling:** the top of the memory, declared by its principal (in the reference layout, the `.acm-root` marker); resolution never looks above it.
- **Marker:** a label on a record that flags a decision or a reversal, so that views can select it.
- **Acceptance boundary:** the mechanism that admits records and enforces roles, immutability and collision handling.
- **Acceptance receipt:** durable proof that an identified record content revision was accepted in a scope under stated policy and authority revisions; local writing or queueing does not create it.
- **Projection state:** the usability state of a derived view, including correction coverage; R-19 gives its values and when a view may answer.
- **Retention availability:** the state of a record's source and declared copies; R-08 gives its values and why a missing record is a failure.
- **Retrieval candidate:** one returned memory claim or record together with its source, author, acceptance, projection, policy, conflict and availability state; metadata uncertainty prevents an authoritative-current presentation.
- **Capture-author separation:** the observed agent cannot author or suppress its independent observation record.
- **Convergence:** scoped work-queue exhaustion plus bounded independent evaluation with no findings, not an agent declaration.

*End of specification.*

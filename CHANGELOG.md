# Changelog

## Unreleased - 0.10.0-dev

- Added a reference-layout `skills/` scope so skills derived from a memory's
  records can live with their governing `goal.md`, `learning.md` and `records/`
  instead of requiring a separate work repository.
- Added explicit policy state to the accepted-record envelope.
- Added durable acceptance receipts and four observable submission states.
- Required acceptance-owned record time and order, separate from writer-reported
  event dates, with R-18 checks for forged values and stable retries.
- Added projection freshness, deletion and correction-coverage states.
- Clarified derived-claim source dependence: retellings are not independent
  support, unknown independence stays explicit, and the R-19 check distinguishes
  shared sources from independent observations and follows dependent corrections.
- Added retention and erasure lifecycle states, including incomplete erasure.
- Added provenance/conflict-aware retrieval candidate state.
- Added a cross-requirement exercise composing acceptance, projection,
  correction, erasure and retrieval without selecting an implementation.
- Clarified the trust-state vocabulary and first-reader degraded-state guidance.
- Reconciled ordinary append-only preservation with authorized R-08 erasure.
- The glossary no longer repeats the projection-state and retention values;
  it defines each term and points to R-19 and R-08, the one place they are stated.
- Added `reference-layout/conformance.json`: the reference layout's record
  fields and goal-file markers as examples with expected results, run by each
  implementation so their copies cannot drift.
- Records name their actor mode (human-guided or autonomous); a record's
  standing comes from its tier and evidence, never from its actor mode (R-03,
  R-16).

## v0.9.0 - 2026-11-28

Canonical Agent Context Memory release.

- Restored **Agent Context Memory (ACM)** as the public specification name.
- Defined **Shared ACM** as a team use of ACM, not as a separate product or
  specification name.
- Updated the repository, illustration, citation, and Zenodo metadata to the
  canonical identity.
- Added release relationships to Augmented Individual Intelligence (AII),
  Principles of Earned Autonomy (PEA) v2.4.0, and Agent Evidence Proxy
  (AEP) v0.1.0.
- Preserved historical SACM titles, citations, and archives for versions 0.7.0
  through 0.8.0.

This release does not change any of the 21 numbered requirements, conformance
levels, implementation claims, or the Proposed status of the specification.

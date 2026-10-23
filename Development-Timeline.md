# Development timeline: the first experiments to October 2026

**Snapshot: 23 October 2026.** This page records what we know about the development sequence. The [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) and its linked evidence own the live status.

Dates from the formal phase programme below come from repository records. Pre-programme events are **owner recollections awaiting corroboration**.

## Before July 2026

The owner recalls early CADQuery work, a Lazarus route that could not be made to work on Linux Mint, and the move to a FreeCAD/Python macro. The macro accumulated curves, multi-track work, turnouts, crossings, timbering, chair analysis and output capability. As it grew, the architecture became harder to maintain and increasingly expensive for routine editing.

See [[Origins]] for the provisional early story.

## The accepted milestones

| Date | Phase | What was accepted | Primary record |
| --- | --- | --- | --- |
| 19 July 2026 | 0 | Recoverable baseline and performance-comparison checkpoint, 6/6. | [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) |
| 22 July | 1 | Product, dependency, correctness and performance inventory, 9/9. | [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) |
| 22 July | 2 | Minimal modular foundation and validation harness, 5/5. | [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) |
| 22 July | 3 | First parity-proven vertical slice, 5/5. | [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) |
| 28 July | 4 | Canonical state, signatures and persistence, 6/6. | [Phase 4 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE4_CLOSEOUT.md) |
| 1 August | 5 | Lightweight editing prototype and renderer decision, 4/4. | [Phase 5 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE5_CLOSEOUT.md) |
| 5 September | 6 | Exact-validation and export seam; 4/5 accepted, one performance obligation deferred and unmet. | [Phase 6 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE6_CLOSEOUT.md) |
| 27 September | 7 | Core alignment, station and multiple-track migration, 4/4. | [Phase 7 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE7_CLOSEOUT.md) |
| 3 October | 8 | Turnout, crossover and timbering migration, 4/4. | [Phase 8 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE8_CLOSEOUT.md) |
| 9 October | 9A | Procedural chair architecture, 4/4 in a reference-only research scope. | [Phase 9A close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE9A_CLOSEOUT.md) |
| 23 October snapshot | 9B | Core chair/support production-completion phase still open at 3/6 accepted exits. | [Current phase evidence](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/current/PHASE_EVIDENCE.md) |

Phase completion only means the specified criteria were met. It is not interchangeable with production clearance, full product parity or release readiness.

## What happened between the milestones

### July: a convincing picture can still be wrong

[PR #4](https://github.com/Richard-Gnitnub/tracktemplate/pull/4) records a useful correction during the transition-preview work. Review found that an interior station had been treated as a complete shorter clothoid. The implementation and its contributing test oracle were corrected against independently evaluated analytical coordinates.

The endpoints matched, but that did not prove the geometry between them. See [[The-Clothoid-That-Passed-Its-Test]] for the calculation and why the first test missed it.

### July–August: a light view with real railway identity

Phase 5 explored a Coin representation derived from railway state. [PR #6](https://github.com/Richard-Gnitnub/tracktemplate/pull/6) demonstrated a bounded real-GUI display without creating a FreeCAD Part shape. [PR #7](https://github.com/Richard-Gnitnub/tracktemplate/pull/7) then tested mouse-driven selection and mapping back to stable domain identities.

The useful distinction was that the visible line could represent a railway object without becoming the railway object itself. It suggested a way to keep routine editing light. The initial prototype still had much more to prove; see [[Drawing-Track-Without-Solids]].

### September: deciding not to call unfinished performance work complete

Phase 6 delivered important exact-validation and failure-safe export evidence. The required end-to-end resource improvement, however, was not shown. Decision D-P6-008 preserved the unfinished performance obligation for Phase 10 beta acceptance instead of stretching a narrower benchmark into a broader claim.

The team could demonstrate correct output without demonstrating the required performance improvement. The [Phase 6 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE6_CLOSEOUT.md) preserves the distinction.

### September–October: railway behaviour crosses the modular boundary

Phase 7 migrated Core alignment, station and multiple-track capability. Phase 8 addressed turnouts, crossovers and timbering. The challenge was to retain geometry, topology, identities, ordering and operator behaviour while moving the implementation.

The [Phase 7](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE7_CLOSEOUT.md) and [Phase 8](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE8_CLOSEOUT.md) close-outs carry the actual evidence and limitations.

### October: a chair generator is only part of the problem

Phase 9A accepted a procedural chair architecture and bounded S1 reference-only research proof. Phase 9B exposed the harder work of complete and repeatable shapes, supporting components, provenance, licences and production qualification.

The retained LMS development chair had passing native checks, but the full validation suite reported a **STEP reload failure** at the October snapshot. STEP output, physical fit, rights and production clearance had not been accepted.

A procedural result, an accurate prototype dimension, a comparison with Templot and a cleared manufacturing package each need their own evidence. The story is in [[Chairs-Drawings-And-Provenance]]; the primary records are [Phase 9A](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE9A_CLOSEOUT.md), [Phase 9B evidence](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/current/PHASE_EVIDENCE.md) and [Provenance](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROVENANCE.md).

## Stories not yet fully reconstructed

- **Automated sleeper lacing.** The owner described this as a particularly satisfying recent modification in October 2026. We still need the exact source, screenshot, date and validation before assigning an accepted capability status.
- **Direct exterior-shell chair construction.** The project considered shared-topology surface assembly rather than depending on a large Boolean union. We must separate proposal review from what was actually built and tested.
- **From scans and historical drawings to parameters.** Reverse-engineering reference geometry into editable railway definitions remains experimental. A scan is evidence, not automatically an authoritative chair definition.
- **Learning to recover safely.** [[The-Worktree-That-Looked-Empty]] covers the PyCharm alignment, stash and worktree-retirement incidents. The [Learning from Experience](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md) ledger still contains other testing and failure-classification stories worth reconstructing.

## After this snapshot

The accepted programme placed workbench integration and beta Addon packaging in Phase 10, followed by stabilisation and release qualification in Phase 11. Neither phase had started at the 23 October snapshot. Later pages should be added when outcomes are actually evidenced and accepted, not predicted.

We will add earlier artefacts when we find them, including work that led nowhere.
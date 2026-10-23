# Origins: from CADQuery to FreeCAD

*How the project developed before it acquired a formal phase plan.*

This first account combines the project owner's recollections with surviving repository records. **The early sequence is provisional.** We still need dates, early source files and screenshots before claiming a complete history.

## The attraction of railway-led design

Templot models railway relationships and construction rules rather than asking users to assemble track from arbitrary drawing primitives. TrackTemplate's eventual aim was to work with railway intent inside FreeCAD, then derive geometry for inspection and manufacture.

The [Product Vision](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PRODUCT_VISION.md) records this direction. We cannot assume the first experiments had the same architecture in mind.

## Before the formal programme

### CADQuery: an early experiment

**Owner recollection, 19 October 2026:** the project began with CADQuery nearly two years earlier. That gives us an approximate starting period, not a confirmed date.

We have yet to recover the earliest model, the original engineering question, what worked and precisely why this approach was set aside. The change of direction was not inevitable.

### Lazarus: a route that did not work locally

**Owner recollection, 19 October 2026:** an attempt to use a Lazarus route could not be made to work on the owner's Linux Mint setup.

That describes the owner's attempt. It does **not** establish that Lazarus or Templot cannot run on Linux. We still need to establish which build failed, how and why, and whether that experience influenced the choice of FreeCAD.

### FreeCAD: capability and an accumulating cost

The project moved to a Python macro inside FreeCAD. The environment brought document objects, geometric construction, persistence and export into reach, and the macro steadily demonstrated more railway functionality.

The accepted [Architecture](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/ARCHITECTURE.md) describes the growth: curves and easements, straight and station work, multiple tracks, turnouts, crossovers, timbering, chair analysis and production export.

As capability grew, domain rules, FreeCAD document management, display, exact shape generation, persistence and output ended up in one increasingly resource-intensive macro.

The macro proved that useful railway calculations and workflows worked in FreeCAD. The difficulty was moving them into smaller components without changing their results.

**Owner recollection, 23 October 2026:** the resource demands were accompanied by a cumbersome development process, with different iterations of code copied from LLM chats. The owner’s subsequent interest in agentic coding, context recovery and progressive disclosure is recorded in [[When-The-Macro-Outgrew-Itself]].

## Templot source and provenance

The legacy macro is **source-informed**, not documented as a clean-room implementation. The project's [Provenance record](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROVENANCE.md) identifies explicit references to Templot5 revision 556b source files and routines involving switches, mathematics, timbering, chairs and DXF.

In July 2026 the team recorded the upstream source snapshot, notices and redistribution boundaries. It adopted a conservative GPL-compatible approach, while keeping source expression, engineering methods, factual dimensions and generated output distinct. These records do not decide the legal status of every individual shape or formula.

The later procedural chair work made the distinction harder to ignore. A new generator can still use reference-only geometry. Independent railway drawings, including LMS material, offer a possible source for prototype dimensions, but rights, accuracy, rail fit and production checks still have to be established.

This history credits Templot's influence and Martin Wynne's work without suggesting that TrackTemplate is an official Templot project or that the original implementation has been independently re-created.

## The decision to modularise

By July 2026, the accepted **TrackTemplate Core** programme had a defined job: move the macro's accepted behaviour into a modular FreeCAD workbench, while keeping the comparison and recovery routes.

The repository distinguishes three checkpoints:

- **B14 — AdvancedTurnout.FCMacro:** the immutable legacy comparison oracle.
- **B15 — the accepted long macro:** the behavioural reference.
- **B16 — TrackTemplate.FCMacro and the modular package:** the development checkpoint intended to become the authoritative workbench implementation.

See [repository guidance](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/AGENTS.md). These are roles in one migration, not three separate products.

Every migration step had to preserve accepted geometry, identities, operator work and output. Failure recovery mattered as much as a successful demonstration.

## The earliest accepted milestones

The [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) records:

- **19 July 2026:** Phase 0 completed — recoverable baseline and comparison checkpoint.
- **22 July:** Phases 1–3 completed — inventory, modular foundation and first parity-proven vertical slice.
- **28 July:** Phase 4 completed — canonical state, signatures and persistence.
- **1 August:** Phase 5 completed — lightweight editing prototype and renderer decision.

The subsequent work is covered in [[Development-Timeline]]. These milestones were accepted within their specified scopes; they were not a release.

## Questions to fill with the owner's own memories

1. What prompted the very first CADQuery experiment? Can we find its file or a screenshot?
2. Which specific Lazarus attempt failed, and why?
3. When did the FreeCAD macro first produce a result that felt genuinely useful?
4. Which unexpected defect most changed the direction of the project?
5. What did the owner imagine TrackTemplate would eventually become at each stage?
6. Who and what should be credited in this first chapter?

These questions stay open until we find the files or hear the account from someone who was there.

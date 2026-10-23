# Origins: from CADQuery to FreeCAD

*How the project developed before it acquired a formal phase plan.*

This first account combines the project owner's recollections with surviving repository records. **The early sequence is provisional.** We still need dates, early source files and screenshots before claiming a complete history.

## The attraction of railway-led design

Templot offered an important example: model railway track designed around railway relationships and construction rules, rather than arbitrary drawing primitives. TrackTemplate's eventual ambition was to express that kind of railway intent in a FreeCAD-native environment, then derive geometry for inspection and manufacture.

That ambition is now recorded in the [Product Vision](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PRODUCT_VISION.md). It is the result of the journey, however, not proof that the first experiments already had this architecture.

## Before the formal programme

### CADQuery: an early experiment

**Owner recollection, 19 October 2026:** the project began with CADQuery nearly two years earlier. That gives us an approximate starting period, not a confirmed date.

We have yet to recover the earliest model, the original engineering question, what worked and precisely why this approach was set aside. Those details are more interesting than retrospectively presenting the move as inevitable.

### Lazarus: a route that did not work locally

**Owner recollection, 19 October 2026:** an attempt to use a Lazarus route could not be made to work on the owner's Linux Mint setup.

That describes the particular development attempt. It is **not** a general claim that Lazarus or Templot is incapable of running on Linux. The relevant question for this history is what the owner tried, which build or runtime obstacle arose, and what it taught us about choosing a practical host.

### FreeCAD: capability and an accumulating cost

The project moved to a Python macro inside FreeCAD. The environment brought document objects, geometric construction, persistence and export into reach, and the macro steadily demonstrated more railway functionality.

The accepted [Architecture](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/ARCHITECTURE.md) describes the growth: curves and easements, straight and station work, multiple tracks, turnouts, crossovers, timbering, chair analysis and production export.

But there was a cost. Domain rules, FreeCAD document management, display, exact shape generation, persistence and output became concentrated in one increasingly resource-intensive macro.

The macro was not therefore a failed product to throw away. It was proof that valuable railway calculations and workflows existed. The challenge became preserving that behaviour while moving it into a more sustainable architecture.

## Being honest about Templot lineage

The legacy macro is **source-informed**, not documented as a clean-room implementation. The project's [Provenance record](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROVENANCE.md) identifies explicit references to Templot5 revision 556b source files and routines involving switches, mathematics, timbering, chairs and DXF.

In July 2026 the team recorded the upstream source snapshot, notices and redistribution boundaries. It adopted a conservative GPL-compatible approach, while keeping source expression, engineering methods, factual dimensions and generated output distinct. These records do not decide the legal status of every individual shape or formula.

This became particularly important during the later procedural chair work. A generator can be technically new yet still consume reference-only geometry. Independent railway drawings, including LMS material, offer a possible evidential route for prototype dimensions, but the rights, accuracy, rail fit and production checks remain separate.

This history credits Templot's influence and Martin Wynne's work without suggesting that TrackTemplate is an official Templot project or that the original implementation has been independently re-created.

## The decision to modularise

By July 2026, adding more features to the macro was no longer the whole objective. The accepted programme became **TrackTemplate Core**: migrate accepted macro behaviour into a modular FreeCAD workbench with a reliable comparison and recovery route.

The repository distinguishes three checkpoints:

- **B14 — AdvancedTurnout.FCMacro:** the immutable legacy comparison oracle.
- **B15 — the accepted long macro:** the behavioural reference.
- **B16 — TrackTemplate.FCMacro and the modular package:** the development checkpoint intended to become the authoritative workbench implementation.

See [repository guidance](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/AGENTS.md). These are roles in one migration, not three separate products.

The most important question changed from *Can this produce the geometry?* to *Can the new implementation preserve accepted geometry, identities, operator work and outputs, even when something fails?*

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

The early history can remain incomplete while we collect evidence. There is no value in pretending to know what has not yet been recovered.

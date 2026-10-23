# TrackTemplate: the engineering journey

*An evolving history of an experimental FreeCAD workbench for model railway track.*

**Historical snapshot: 23 October 2026.** This wiki is a retrospective account, not a release guide or a live engineering-status record.

TrackTemplate grew from exploratory work on railway geometry into a much larger attempt to make model railway track editable, inspectable and eventually manufacturable inside FreeCAD. Along the way there have been useful experiments, awkward failures, changing assumptions and those satisfying moments when a difficult idea finally worked.

The repository records what changed, what passed validation and what the project owner accepted. This wiki preserves the other half of the story: **what we thought, why we tried it, what surprised us and what we learnt**.

## Begin here

- [[Origins]] — the early CADQuery work, the Lazarus detour, the FreeCAD macro and Templot's influence.
- [[Development-Timeline]] — a chronological account of the accepted phases, revealing experiments and unresolved problems, with links to the original evidence.

These three pages are a starting point. Future stories can cover the lightweight Coin display, undo and recovery, export, railway geometry, turnouts, sleeper arrangements, procedural chairs, historical drawings and the owner's experimental automated sleeper lacing.

## The idea that runs through the project

TrackTemplate is not intended merely to draw something that looks like track. The aim is to keep **railway intent** — parameters, alignments, relationships, identities, construction rules and decisions — so that the displayed or manufactured geometry can be derived from it.

The original FreeCAD macro demonstrated useful capability, but it also gathered railway calculations, document objects, visual display, exact geometry, persistence and export into one increasingly resource-intensive implementation.

That led to a turning point. The accepted architecture separates authoritative railway state and analysis from disposable views and exact shapes. Routine editing is intended to use a light Coin-based 2D or pseudo-2D representation; exact geometry is constructed when explicitly needed for inspection, validation or output.

The [Product Vision](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PRODUCT_VISION.md) explains the intended workbench. The [Architecture](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/ARCHITECTURE.md) explains its technical direction. They do not imply that every intended capability is already implemented.

## The failures belong here too

Some of the most useful lessons came from an approach that could not be made to work, a convincing-looking shape that was mathematically wrong, an export that failed to reload, or a performance result that did not meet the requirement.

We want to record those honestly, without turning the wiki into a second acceptance register. Historical articles will distinguish:

- **Repository evidence:** source, test, measurement, pull request or accepted decision, with a link.
- **Owner recollection:** what the owner remembers, including early work that predates the formal records.
- **Retrospective interpretation:** why an event seems important now.
- **Open question:** a missing date, source or explanation that still needs checking.

An entry can remain a good story even when some details are uncertain. Inventing those details would make it a poorer history.

## Where things stood at this snapshot

By 23 October 2026 the repository recorded completion of Phases 0–9A within their defined boundaries. Phase 9B was **open at 3/6 accepted exits**. Output remained **private-development**, and production, release and some performance obligations remained unresolved.

For live status, use the [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) and [current phase evidence](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/current/PHASE_EVIDENCE.md).

## Sources, credit and boundaries

The wiki explains and links to the authoritative material; it does not replace it:

- [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) and [Capability Matrix](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/CAPABILITY_MATRIX.md).
- [Learning from Experience](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md).
- [Source Provenance](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROVENANCE.md) and [Licensing Boundaries](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LICENSING_BOUNDARIES.md).

Templot, Martin Wynne and the OpenTemplot contributors deserve clear acknowledgement. TrackTemplate is a separate, Templot-influenced experimental project; that does not imply endorsement, parity or clearance to redistribute every source-derived drawing or output. Third-party images and drawings require a rights check before publication.

*The best version of this history will grow as older files, photographs, conversations and personal recollections are recovered.*

# TrackTemplate: how we got here

*Notes from building an experimental FreeCAD workbench for model railway track.*

**Historical snapshot: 23 October 2026.** This wiki is a retrospective account, not a release guide or a live engineering-status record.

The project started with experiments in railway geometry. By July 2026, those experiments had grown into a substantial FreeCAD macro. It could do useful work, but railway calculations, display, document handling and export had become difficult to separate. TrackTemplate grew out of the decision to keep the behaviour we valued and rebuild the software around it.

The repository records what changed, what passed validation and what the project owner accepted. Here we can record why we tried something, what broke, which assumptions changed and the occasional surprise that made the next step possible.

## Begin here

- [[Origins]] — the early CADQuery work, the Lazarus detour, the FreeCAD macro and Templot's influence.
- [[When-The-Macro-Outgrew-Itself]] — the move from LLM chat and copy-and-paste coding towards agents, recovery procedures and repository skills.
- [[When-The-Agents-Went-In-Circles]] — why Chief of Staff and Continue were developed, and how the repair limit became a proper stop rule.
- [[Context-Windows-and-the-Cost-of-Chatter]] — how context recovery, skill discovery and Caveman grew out of expensive early Codex sessions.
- [[When-Every-Change-Became-a-Documentation-Job]] — how we stopped Codex rewriting the reference library after every small change.
- [[Getting-the-Words-to-Stop-Moving]] — ASD-STE100, technical terminology, writing loops and the cost of teaching Codex to stop.
- [[Development-Timeline]] — a chronological account of the accepted phases, revealing experiments and unresolved problems, with links to the original evidence.
- [[Drawing-Track-Without-Solids]] — why Phase 5 chose a Coin-based view, and what it took to make a visible line selectable and editable in FreeCAD.
- [[Getting-the-Curves-and-the-Gaps-Right]] — railway calculations for easements, parallel tracks, crossovers and the gaps between them.
- [[The-Clothoid-That-Passed-Its-Test]] — a transition calculation whose original test agreed with the mistake.
- [[Why-I-Wanted-Automated-Sleeper-Lacing]] — why the timbering detail matters, and what the experiments have yet to prove.
- [[Chairs-Drawings-And-Provenance]] — the chair generator, the LMS prototype and the problem of establishing source geometry.
- [Engineering Lessons: Validating Chair Placement Across Curved Trackwork](https://github.com/Richard-Gnitnub/tracktemplate/wiki/Engineering%E2%80%90Lessons%E2%80%90Validating%E2%80%90Chair%E2%80%90Placement%E2%80%90Across%E2%80%90Curved%E2%80%90Trackwork) — the X1-Z rail-branch assumption that passed standalone checks but failed native source comparison.
- [[The-Worktree-That-Looked-Empty]] — how merged work, ignored files, stashes and backups changed the recovery process.

Other stories still need writing: undo and recovery, export, turnouts, fuller sleeper-arrangement research and direct exterior-shell construction.

## What the architecture tries to preserve

TrackTemplate keeps **railway intent**: parameters, alignments, relationships, identities, construction rules, decisions and production intent. The screen image and manufactured geometry are generated from that information.

The original FreeCAD macro demonstrated useful capability, but it also gathered railway calculations, document objects, visual display, exact geometry, persistence and export into one increasingly resource-intensive implementation.

The accepted architecture separates authoritative railway state and analysis from disposable views and exact shapes. Routine editing is intended to use a light Coin-based 2D or pseudo-2D representation; exact geometry is constructed when explicitly needed for inspection, validation or output.

The [Product Vision](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PRODUCT_VISION.md) explains the intended workbench. The [Architecture](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/ARCHITECTURE.md) explains its technical direction. They do not imply that every intended capability is already implemented.

## The failures belong here too

The history includes a route that would not run on the owner's Linux setup, a clothoid sampling error that survived its first test, an export that failed to reload and a performance result that did not meet the requirement.

We want to record those honestly, without turning the wiki into a second acceptance register. Historical articles will distinguish:

- **Repository evidence:** source, test, measurement, pull request or accepted decision, with a link.
- **Owner recollection:** what the owner remembers, including early work that predates the formal records.
- **Retrospective interpretation:** why an event seems important now.
- **Open question:** a missing date, source or explanation that still needs checking.

If we cannot find the date or the original file, we will say so.

## Where things stood at this snapshot

By 23 October 2026 the repository recorded completion of Phases 0–9A within their defined boundaries. Phase 9B was **open at 3/6 accepted exits**. Output remained **private-development**, and production, release and some performance obligations remained unresolved.

For live status, use the [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) and [current phase evidence](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/current/PHASE_EVIDENCE.md).

## Sources, credit and boundaries

The wiki explains and links to the authoritative material; it does not replace it:

- [Project Plan](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROJECT_PLAN.md) and [Capability Matrix](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/CAPABILITY_MATRIX.md).
- [Learning from Experience](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md).
- [Source Provenance](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROVENANCE.md) and [Licensing Boundaries](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LICENSING_BOUNDARIES.md).

Templot, Martin Wynne and the OpenTemplot contributors deserve clear acknowledgement. TrackTemplate is a separate, Templot-influenced experimental project; that does not imply endorsement, parity or clearance to redistribute every source-derived drawing or output. Third-party images and drawings require a rights check before publication.

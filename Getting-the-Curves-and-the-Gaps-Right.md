# Getting the curves and the gaps right

*Owner recollection, recorded 23 October 2026, with later repository evidence used to check what was actually demonstrated. This is the reason for the railway calculations, not a claim that every combination is supported in the modular workbench.*

I nearly left out one of the things that made me want to write TrackTemplate in the first place: the railway mathematics. I'd spent enough time thinking about how to draw the track that I sometimes forgot why I wanted the computer to do it.

Take a corner. I wanted to define an **easement into the curve**, a section of **constant radius**, and an **easement out again**. The change in curvature has to follow the intended transition, and the pieces must meet in the right position and direction. I don't want to sit there drawing arcs, nudging their ends and guessing whether a line is tangent.

## Now put a second line alongside it

The interesting bit comes when there are two running lines. Give them easements and a constant-radius section, and the tracks have related but different geometry. The gap between them needs a rule. It might be a specified track-centre spacing, or a deliberate change in spacing along a transition. Either way, it needs calculating at the relevant positions, not judging from a pair of lines that happen to look parallel on screen.

A simple copy-and-offset operation does not settle all of that. I want the application to know the station along each alignment, the local direction, the radius and the spacing requirement. If I change one of those inputs, it should recalculate the related track and tell me when the requested geometry cannot be produced.

This is where I find the maths particularly satisfying. You specify what you mean in railway terms, and the software works out the geometry. There's much less opportunity for a succession of small manual corrections to become the design.

## Then try to fit a crossover

Now imagine placing a crossover where one turnout sits on a straight and the other is in an easement, or where the alignment changes from an easement to a constant radius. Those are the combinations that interest me. The host track's position and tangent change with its station. The turnout roads and the connecting track have their own geometry, radii and clearance requirements. All of them have to meet.

A nice-looking connector is not sufficient. The gauge, intended track spacing, turnout orientation and minimum permitted radii still matter. The software ought to calculate the placement, check the whole arrangement and explain any conflict before committing it to a FreeCAD document.

That is a design ambition for the complete workbench. The repository does **not** yet prove an accepted general workflow for crossovers between arbitrary straight, eased and circular segments.

## A useful warning from the original macro

One of the early crossover investigations showed exactly why those checks matter. In the fixed XO-001 example, the old macro's preview could accept a placement when the connecting track met a requested **600 mm minimum radius**. But one mapped turnout road would have a radius of about **540.85 mm**. The complete arrangement should have failed the 600 mm rule, and it did fail later during construction.

Nothing about that was solved by drawing the connector more neatly. The check needed to consider *both turnout roads and the connector* before any expensive exact geometry was built. We kept that mismatch as a known legacy defect and wrote a successor rule for a shared analytical feasibility check.

There was another lesson with clothoids: an early transition-preview sampler agreed with its own incorrect test points. That strengthened my view that the railway calculations need independently derived checks, including points along the easement, rather than just agreement at the end.

## What the evidence actually covers

The legacy B14/B15 macro has bounded evidence for curves, easements, a fixed pair of tracks and a specific crossover. The modular B16 workbench has accepted parts of the Entry/Exit transition calculations and spacing-matched centreline work. That is meaningful progress, but it does not mean the full crossover workflow, sleeper arrangement or general widening has migrated.

For me, this is the point of TrackTemplate. I want to enter a railway problem, let the software work through the maths and get a result I can inspect and change. I can always draw an offset line in CAD. Working out whether that line describes a valid piece of railway is the more interesting job.

## Checking the record

- [Capability Matrix](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/CAPABILITY_MATRIX.md): the bounded legacy and B16 geometry, parallel-track and crossover evidence.
- [Transition calculation pilot](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/contracts/phase1-transition-pilot.json): the original clothoid displacement, transition offset and transition-length solver contracts.
- [Crossover feasibility characterisation](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/contracts/phase1-crossover-feasibility.json): the 600 mm radius example and the required successor preflight.
- [The clothoid that passed its own test](The-Clothoid-That-Passed-Its-Test): how an incorrect intermediate-point calculation survived the first test.

*Still to prove: complete mixed-segment crossover placement and spacing behaviour, with independent railway calculations and suitable FreeCAD workflow evidence.*
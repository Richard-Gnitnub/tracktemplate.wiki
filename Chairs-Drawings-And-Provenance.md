# Chairs, drawings and provenance

*What the first procedural chair work proved, and what it left for later. October 2026.*

An ordinary bullhead rail chair looks manageable until you start asking what defines it. There is a casting, a key, the rail it supports, contact surfaces and all the dimensions needed to put those pieces together. A chair beside a turnout or common crossing adds its own demands. A convincing FreeCAD model is only one part of the job.

The attraction of a procedural generator is straightforward: define the railway component in data and let the software build its geometry. Change a supported dimension or arrangement, and the generated form should follow. It also gives us somewhere to record where each dimension came from.

## First, make the generator work

Phase 9A used the ordinary **S1** chair as a bounded reference. A frozen **five-component S1 definition** and an **L1 chair with a different component pattern** ran through the same neutral schema and procedural generator. The team checked package loading, round trips, rejected inputs and frozen comparisons. FreeCAD evidence and independent review supported the restricted research result.

On **9 October 2026**, the owner accepted Phase 9A at **4/4 exits**, but only for that **reference-only architecture proof**. It did not establish independently measured prototype dimensions, physical fit or a production chair family. The [Phase 9A close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE9A_CLOSEOUT.md) preserves those limits.

## Where the geometry comes from

The next question was more interesting to Richard than simply making another S1: could the same method create chairs using historical railway drawings rather than relying on Templot's specific geometry?

The **LMS 1928 drawings** became a starting point for an experimental ordinary chair. Research also widened to slide, bridge, check and crossing chairs, rail sections, keys and sleeper arrangements. Those are different engineering problems, not just variations of a single S1 solid.

Historical drawings can supply excellent evidence, but they rarely answer every modelling question. Some dimensions and interfaces need interpretation or further sources. A drawing that can be viewed freely is not necessarily cleared for every form of reuse. Nor does independently writing generator code automatically give every generated chair an independent data pedigree.

This matters because TrackTemplate's earlier macro is explicitly **source-informed** by Templot5. The repository records the source and the GPL notices. It also keeps Templot-specific chair data, third-party drawings, project measurements and generated output in separate provenance categories. The [Provenance](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROVENANCE.md) and [Licensing Boundaries](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LICENSING_BOUNDARIES.md) records are the starting points; the wiki does not settle the legal questions.

## A prototype with a stubborn STEP failure

The retained LMS development model grew into a casting, a key and a reference rail. It passed **12 native checks**, reloaded as a FreeCAD document and received **PASS WITH FINDINGS** from independent review for that limited native result.

The full validation suite still failed. Reloading the STEP output reported `BOPAlgo_InvalidCurveOnSurface`. Physical fit, insertion, retention and manufacturing capability also remained unproved. The pleasant surprise was how far the native model had come; the setback was that a working FreeCAD document was not yet a dependable exported solid.

On **18 October**, Richard recorded this first LMS chair as a **prototype** and paused further LMS development until after Phase 11. He directed the project to build out the Templot chair inventory for **private modelling and TrackTemplate development** in the meantime. That decision did not grant distribution rights or accept the failed STEP proof.

This remains an experiment worth keeping. Richard also wants to explore turning scans of real objects or hand-drawn references into editable railway parameters, including more difficult crossing chairs. As at this snapshot, that was a design aim, not a validated reverse-engineering route.

**Original records:** [Phase 9A close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE9A_CLOSEOUT.md), [Phase 9B evidence and D-P9-018 owner decision](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/current/PHASE_EVIDENCE.md#lms-chair-record-and-templot-development-panel), [Provenance](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/PROVENANCE.md).

**Still worth adding:** the original LMS drawing identifiers, images of the prototype and the owner's notes on which features were easiest or hardest to derive. We should check their source and publication permissions first.

# Why I wanted automated sleeper lacing

*Owner recollection, recorded 23 October 2026. The newer lacing work discussed here is experimental. Its screenshots are not a record of engineering acceptance.*

I was looking over some recent TrackTemplate images, including work Codex had been doing, and one detail stood out: my modification for automated sleeper lacing. It is probably not the feature that would catch everybody's eye, but I rather like it.

Rails tend to get the attention. On a model railway, though, the sleepers and turnout timbers matter just as much to how convincing the finished formation looks. A length of plain track is fairly straightforward. Bring two tracks together, add a crossover or work around a set of points, and the arrangement becomes more involved. I wanted the software to do the repetitive positioning and leave me to make the railway decisions.

## Why doing it by eye was never quite enough

I could draw sleepers one at a time or move them about until the result looked reasonable. That rather defeats the purpose of writing a railway design tool. Each piece of timbering has a relationship to the rails, the nearby formation and, potentially, to other sleepers or timbers. Alter the geometry and those relationships may need recalculating.

There's a historical question as well. Different companies used different permanent-way arrangements, and spacing near rail joints was not necessarily the same as the ordinary spacing farther along a rail. The LMS drawings are one of the sources I have been looking at, but one drawing must not quietly become the rule for every railway or period.

For me, automation should carry out an understood arrangement. It should not invent a historically correct answer because the picture looks tidy. That is also why I want to keep prototype dimensions, model-making adjustments and the odd bit of modeller's licence separate.

## What we had already learned from the macro

This idea has an earlier relative in the FreeCAD macro. In July, we characterised automatic **crossover timbering** for a fixed curved-host example called XO-001. Its recorded result had **86 effective timbers**, including **16 shared timbers**, with no unresolved production conflicts in that fixture. There were no interlaced pairs in that particular result, so it would be misleading to call it proof of the newer lacing experiment.

The exercise also uncovered three faults worth remembering. A reused result could carry older analysis information; hiding the display could trigger unnecessary recalculation; and an injected failure could leave an untagged FreeCAD object behind. The timber arrangement might look right while its surrounding software still needed work.

## Where I'd like to take it

The recent sleeper-lacing modification is a promising experiment, not a settled general-purpose tool. I still want to see exactly which arrangements it can handle, how it responds when the track changes, and whether its choices match independently checked prototype evidence. More complex pointwork will be a better test than an attractive screenshot.

There is something satisfying about the idea, though. I can describe a piece of railway and let TrackTemplate work out the corresponding sleeper arrangement, rather than spending an evening nudging individual lines around in CAD.

## Checking the record

- [Legacy automatic crossover-timbering characterisation](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/contracts/phase1-crossover-timbering.json) records the fixed XO-001 counts, three defects and the limits of that evidence.
- [Capability Matrix](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/CAPABILITY_MATRIX.md) distinguishes the bounded legacy result from the still-unmigrated sleeper and turnout-timber capability in B16.
- [Historical permanent-way standards proposal, issue #192](https://github.com/Richard-Gnitnub/tracktemplate/issues/192) covers railway-company practices, sleeper arrangements and joint spacing. It remains a proposal.

*Still to check: the precise rules exercised by the October lacing demonstration and the original images. This account records my reason for wanting it, not a claim that every arrangement has been validated.*
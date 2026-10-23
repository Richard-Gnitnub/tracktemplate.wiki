# The clothoid that passed its own test

*A transition-preview error caught during Phase 4, July 2026.*

In late July, TrackTemplate needed points along a curved transition so that a future renderer could draw a preview. This was still railway geometry work; no FreeCAD display had been chosen for it.

The accepted B14/B15 calculation already gave the transition endpoint. The new code had to preserve that result and supply the points between the start and end. [PR #4](https://github.com/Richard-Gnitnub/tracktemplate/pull/4) used a 300 mm transition divided into four segments, giving stations at 0, 75, 150, 225 and 300 mm.

The first implementation passed its focused test. A read-only review then found that its interior points were wrong.

## The length that changed when it should not have

At an intermediate station, the code treated the distance travelled so far as the length of a complete new clothoid. The point 75 mm along a 300 mm transition was, in effect, calculated as the endpoint of a 75 mm transition.

That changes the curve. For this type of clothoid, the tangent angle at station *s* is:

`angle = s² / (2 × radius × total transition length)`

The **total transition length** stays at 300 mm for every station. Only *s* changes. Using 75 mm as both station and total length produces a different angle and position.

At the final station, however, *s* equals the full transition length. Both methods arrive at the same endpoint. An endpoint-only check would never have found the error.

There was a second problem. The test's expected interior coordinates followed the same mistaken assumption as the implementation. The two agreed, so the test passed. The review classified this as an implementation defect with a contributing test-or-oracle defect.

## Repairing the calculation and its evidence

The corrected sampler keeps the original total length fixed at every station. The expected interior coordinates were then calculated separately from the analytical Fresnel power series, rather than from the procedure under test.

The revised proof checked each sampled point, the tangent angle and exact parity with the established endpoint calculation. It also exercised the preview's identity, regeneration, invalidation and save/reopen behaviour. The resulting change passed the focused checks, the qualified FreeCAD persistence fixture and the complete **45/45 CI profile**. The repository also parsed **141 Python and macro files**.

That evidence applied to a renderer-neutral preview scene. It did not demonstrate a visible GUI, exact `Part` geometry, export or production output, and PR #4 did not close a Phase 4 exit.

The uncomfortable part is that both the code and its test had looked consistent. An independent set of expected coordinates, plus somebody asking the right question about the interior stations, made the difference.

**Original record:** [PR #4](https://github.com/Richard-Gnitnub/tracktemplate/pull/4) and the [Phase 4 transition-preview account](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE4_CLOSEOUT.md#renderer-neutral-transition-preview-scene).

**Still missing from this account:** whether the owner saw the incorrect plotted curve before the review. The source proves an incorrect calculation, not an observed GUI failure.

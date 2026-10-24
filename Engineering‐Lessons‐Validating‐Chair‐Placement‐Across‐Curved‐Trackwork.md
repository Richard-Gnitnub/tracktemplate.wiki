# Engineering Lessons: Validating Chair Placement Across Curved Trackwork

**Project:** TrackTemplate  
**Case study:** XO-001 crossover, CCL/CCR chair placement  
**Status:** Engineering investigation; not production acceptance

## 1. Background

TrackTemplate is intended to support parametric railway geometry, including turnouts and crossovers that inherit curvature from their host track.

The user can configure a minimum permissible resulting radius. Within the supported geometry and physical-fit constraints, chair placement must respond correctly to changes in track alignment.

This creates a challenge: a chair must follow the correct railway geometry without losing its intended relationship with the rail, timber or neighbouring components.

## 2. The X1-Z Failure

During development of CCL/CCR chair placement, Codex attempted to add 16 specialist positions to the XO-001 crossover.

The implementation assumed that the chair at X1-Z referenced a straight rail. The new test oracle made the same assumption.

Consequently, the initial standalone checks passed.

However, native FreeCAD preflight compared the result with the Templot source and detected a discrepancy: Templot uses the curved rail branch at X1-Z.

The independent review was blocked. The candidate was preserved without integration.

No defect in the retained chair geometry was established.

## 3. Two Different Forms of Curvature

A critical distinction emerged.

Curvature within the turnout describes the relationship between its constituent railway routes. The turnout road, switch rails and crossing geometry can have different directions even when the host track is straight.

Inherited host curvature describes how the whole turnout follows the alignment on which it is placed.

These are different calculations and require separate validation.

Testing several host radii cannot, by itself, demonstrate correct rail-branch selection inside the turnout.

## 4. What the Existing Tests Demonstrate

TrackTemplate already has validation for straight and curved inherited trackwork, together with minimum-radius acceptance and rejection.

Relevant repository tests include:

- [tests/validate_phase8_crossover_preflight.py](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/tests/validate_phase8_crossover_preflight.py)
- [tests/freecad_validate_phase8_curved_host_crossover.py](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/tests/freecad_validate_phase8_curved_host_crossover.py)
- [tests/validate_phase9b_catalogue_paired_crossover.py](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/tests/validate_phase9b_catalogue_paired_crossover.py)

However, the examined Phase 9B specialist-chair tests rely on bounded reference configurations. Their successful execution does not establish support across every permitted host geometry.

## 5. The Required Validation Model

Future chair-placement validation should distinguish four independent requirements:

1. **Railway correctness:** Identify the correct rail, branch, source station and chair orientation independently of the implementation.
2. **Parametric correctness:** Exercise straight and curved hosts, supported curvature directions and representative radii, including boundary conditions.
3. **Geometric correctness:** Check component positions, orientations, transformations, rail interfaces and physical-fit requirements using qualified engineering references.
4. **Lifecycle correctness:** Preserve stable identities, source data, Undo/Redo behaviour, document integrity and failure-safe operation.

The test strategy should include analytical invariants and boundary cases rather than relying solely on a collection of fixed examples.

An infinite parameter space cannot be tested exhaustively. A combination of independent mathematical checks, representative configurations and qualified native/GUI tests can provide stronger assurance.

## 6. Minimum Radius Is Not Physical-Fit Clearance

TrackTemplate's minimum-radius rule determines whether the proposed railway alignment meets the configured constraint.

It does not automatically establish that a particular physical chair provides the required rail-seat clearance, fixing arrangement or manufacturing suitability.

Those requirements need separate engineering evidence and acceptance criteria.

## 7. Lessons Learned

The X1-Z incident demonstrates why test-first development must use genuinely independent expectations.

A test can pass while checking an incorrect assumption. Independent source evidence, direct geometrical comparisons and review of the governing railway convention are essential.

It also demonstrates the value of bounded repair authority. Codex stopped after exhausting its authorised repair attempts rather than changing more tests to obtain a passing result.

The failed candidate and its evidence were retained for subsequent investigation.

## 8. Outcome and Continuing Work

The incident did not invalidate the previously integrated XO-001 chair work.

The next engineering task is to qualify the correct source geometry for all 16 CCL/CCR positions, identify gaps in curvature coverage and define a bounded implementation with independent tests.

**Engineering principle:** TrackTemplate must validate railway intent independently of the geometry it generates. A passing test is useful evidence only when the test's underlying railway assumptions are correct.

---

*This article records a development lesson. It does not establish new project authority, production clearance or phase-exit acceptance.*
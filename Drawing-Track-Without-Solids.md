# Drawing track without building a solid

*The Coin renderer experiment, 28 July to 1 August 2026.*

The original macro mixed railway calculations and document handling with exact shape construction and display. That was useful for modelling and export, but it made routine editing expensive. Phase 5 asked whether FreeCAD could show a track template, let us select it and edit its parameters without building a dense collection of `Part` shapes every time.

The team tested Coin, the scene-graph system behind FreeCAD's 3D view. It draws lines and other visual elements, but the railway definition stays elsewhere. In the proposed arrangement, a change to the railway parameters produces a new lightweight view. Exact shapes can wait for an explicit validation or output request.

## A red line is a start

[PR #6](https://github.com/Richard-Gnitnub/tracktemplate/pull/6) put a red transition centreline into a real FreeCAD view. One disposable FreeCAD object and one Coin display mode showed the line without creating a `Part` shape. The test mapped a named subelement, `TransitionPreviewCentreline`, back to the corresponding railway identity.

It was a limited result. The selection mapping was programmatic: no one had yet proved that an ordinary mouse click on the line would select the correct railway element.

The route to that screenshot was not smooth. A direct scene-root attachment rendered but crashed Pivy before FreeCAD could issue its selection callback. Moving the selection root into a registered display mode fixed the ViewProvider lifecycle. Another failure was a test-runner race: FreeCAD had not finished showing its main window. The runner was changed to wait for the visible window and the splash screen to disappear. Those were different defects, and the record keeps them separate.

Source: [Phase 5 close-out, ViewProvider experiment](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE5_CLOSEOUT.md#development-only-viewprovider-fixture-tranche).

## Then somebody had to click it

[PR #7](https://github.com/Richard-Gnitnub/tracktemplate/pull/7) made the test find a visible pixel on the red line, move the pointer into FreeCAD's OpenGL view and click. The click needed to invoke `getElementPicked`, not merely select the whole document object.

The first attempts exposed problems in the test harness. A global widget lookup sometimes failed, and the code initially looked for `QOpenGLWidget` in the wrong PySide6 module. After correcting those faults, the qualified GUI proof passed in **six fresh FreeCAD sessions**. Each click selected the intended subelement, mapped back to the same railway identity and left no `Part` shape or open test document behind.

The click completed the round trip from a displayed line to its railway identity. The earlier screenshot had only shown the line.

## Editing, undoing and reopening

The later [PR #26](https://github.com/Richard-Gnitnub/tracktemplate/pull/26) joined the view to a bounded Entry/Exit parameter editor. The owner tested the lifecycle in FreeCAD on **1 August 2026**:

1. Activate two transition previews with values of **300 mm** and **420 mm**.
2. Edit the Exit value to **360 mm**. Only its preview should change.
3. Undo, redo and undo again, restoring **420 mm**.
4. Save. The temporary view and editor state should disappear.
5. Close and reopen the document. The two railway records should survive; explicitly activating the view should rebuild both previews with the restored value.

The recorded test passed. It also rejected a document with no suitable transition records instead of silently attaching an empty scene.

Source: [Phase 5 close-out, owner-operated lifecycle proof](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE5_CLOSEOUT.md#owner-operated-b16-lifecycle-validation).

## The small thing that would not go away

FreeCAD did not expose a qualified Python operation to remove the registered Coin display-mode child completely. Cleanup could remove the active geometry, selection mappings, caches and proxies, but it left **one empty switch child per object**. The accepted Phase 5 decision allowed that confined residue for the tested lifecycle. It did not permit accumulation of live state or establish that a larger workbench could ignore the issue.

That distinction matters. A tidy-looking viewport is not proof that its objects and callbacks have been cleaned up correctly.

## What Phase 5 accepted

On **31 July**, the owner accepted Coin and the demonstrated B16 Entry/Exit editing behaviour under **D-P5-002**. Phase 5 closed on **1 August** with **4/4 exits accepted**. The team also observed bounded **2–32-object** resource behaviour. Those measurements were descriptive, not a whole-layout capacity claim or a general speed guarantee. The wider renderer, normal Addon startup and production output still had work ahead of them.

Later, Phase 6 kept an end-to-end editing-resource improvement requirement **deferred and unmet** under D-P6-008. The Coin proof did not make that separate obligation disappear.

Sources: [Phase 5 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE5_CLOSEOUT.md), [Phase 6 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE6_CLOSEOUT.md), [Architecture](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/ARCHITECTURE.md).

### A gap in the personal account

The technical record is unusually detailed; the owner's memory of seeing that first selectable line is still missing. Was that the moment the workbench started to feel practical? We should add the answer in the owner's own words, with the original screenshots if they can be recovered.

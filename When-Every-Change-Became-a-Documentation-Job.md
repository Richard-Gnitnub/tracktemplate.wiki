# When every change became a documentation job

*Owner recollection, recorded 23 October 2026. Dates and accepted rules below come from the repository; the frustration and cost are my own recollection.*

When I first started using Codex, it seemed to want to update every reference document whenever it changed anything. A small piece of work could turn into a huge response about plans, policies, evidence and status. Then the next change would do much the same again.

I was watching output grow, paying for the tokens and wondering why we needed so many versions of the same update. Worse, the more places we described progress, the harder it became to work out which document was right.

I had a much smaller arrangement in mind. The **pull request** should explain what changed, why, what we tested and what remains unresolved. The **current phase evidence** should hold the working account of progress, including the rougher notes that help the next agent pick things up. The **project plan** should change when the project's overall status or an authorised decision changes. A reference document describing a rule does not need a fresh progress report every time some code changes.

That is fairly obvious when I say it now. Codex was taking a lot of convincing.

## Reducing the writing surface

We didn't arrive at the present arrangement in one decision. On **22 July 2026**, I accepted a smaller documentation update surface. The project plan became the one project-wide live status record. One open-phase record carried the detailed evidence. Earlier completed phases became historical records, and strategy and policy documents stopped repeating each tranche's progress.

Later, we made the change levels more explicit. Routine Level 1 work doesn't need a fresh phase-evidence entry. A Level 2 change gets one short entry in the current evidence. A Level 3 authority decision has its own evidence and decision record, with a linked update to the plan. The rules still need to change when their *meaning* changes, of course, but that requires an actual reason.

Continue and Chief of Staff helped make this practical. Continue has a bounded work cycle; Chief of Staff can stand back, look at what has really advanced and say when the work is going in circles. Neither should turn every ordinary change into a grand rewrite of the reference directory.

## Why I cared so much about it

The big outputs were expensive, and they consumed context that could have gone towards engineering work. I had already learned how easily an agent could lose its place when a session was replaced or a long context became diluted. Making it read several documents containing nearly the same account did not help.

There was also a question of trust. If a document can change merely because Codex thinks it ought to sound better, I cannot easily tell whether a project rule has changed or the wording has drifted. I want to be able to trace an engineering decision to one owner and one piece of evidence.

The repository now puts the short owner view first, followed by the authoritative information and then the proof. Accepted history stays where it is. That makes it easier for me to see what happened without requiring another round of document rewriting.

This also led into a more difficult problem: even when we reduced the number of documents Codex touched, we still had to stop it changing the meaning of the words. That's the story in [[Getting-the-Words-to-Stop-Moving]].

## Checking the record

- [Phase 3 documentation lifecycle housekeeping](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/phase-evidence/PHASE3_TRANSITION_SLICE.md#documentation-lifecycle-housekeeping) records the 22 July decision to reduce the live update surface.
- [Engineering Policy](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/ENGINEERING_POLICY.md#three-change-levels) now distinguishes routine, behavioural and authority changes and sets their evidence requirements.
- [TT-DOC-001 Technical Documentation Profile](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/ENGINEERING_POLICY.md#tt-doc-001-tracktemplate-technical-documentation-profile) sets the owner-view, canonical-information and proof order.
- [Learning from Experience, LFE-018](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md) records the later documentation-architecture lesson.

*The source record establishes the decisions and rules. It does not measure the total tokens or money wasted in the earlier iterations.*
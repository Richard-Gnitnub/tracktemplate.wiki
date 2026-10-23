# The worktree that looked empty

*How TrackTemplate dealt with work that Git did not show, July–October 2026.*

On **25 August 2026**, the team examined a worktree left behind by [PR #56](https://github.com/Richard-Gnitnub/tracktemplate/pull/56). The pull request was merged. The accepted commit contained the branch tip. Git reported no tracked changes.

It still held **144 ignored files**.

Among them were authorised reference material, generated caches, validation evidence and temporary review receipts. The worktree could not be judged safe to remove from its PR status or a clean `git status` result. Git was reporting accurately, but it was answering a narrower question than the one we needed to ask.

That check became [LFE-021](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md): every local file needed a known role and a preservation or removal decision before retirement. An ignored-file rule did not make anything disposable. The recorded retirement assessment was an evidence exercise; the ledger alone does not prove that this particular worktree was removed.

## The earlier warning in PyCharm

The problem had already appeared in another form on **2 August**. Richard's primary PyCharm project still showed work from merged [PR #33](https://github.com/Richard-Gnitnub/tracktemplate/pull/33). Accepted `main` existed as a Git reference, but no working directory had checked it out. Meanwhile, active uncommitted decision work existed only in a temporary worktree.

There was no need to guess which folder was safe to replace. A read-only reconciliation compared Git, GitHub, the filesystem and IDE state. It preserved the active patch before aligning the workspace. The resulting [LFE-016](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md) led to a dedicated IDE-alignment check: the primary project should show accepted `main`, and unfinished development should live in named, persistent worktrees.

The distinction sounds fussy until you are deciding what to delete. A branch name, a working directory and the files an editor has open are three different pieces of state.

## What the backups could actually restore

In **July**, the project had already separated three protections that are easy to confuse. Git preserves committed content. GitHub holds pushed history off the machine. Linux Mint's Timeshift configuration protected system state but excluded the owner's home directory, including the project.

The team made a dated repository snapshot on a separate USB device and proved a restore into an empty directory on **22 July**. A second incremental snapshot also passed. Later checks included the Phase 5 close-out snapshot on **1 August** and a monthly restore on **7 October** from the **4 October** set. The [Recovery and Backup Policy](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/RECOVERY_AND_BACKUP.md) records the scope and the continuing schedule.

Those drills mattered because a successful copy command says little about whether the required files can be recovered. The policy also leaves a limit in plain sight: a recent Timeshift system restore had not been verified at the October snapshot.

## The stash nobody could ignore

By **24 August**, a `git stash` entry remained even though the work it held was already accounted for in named Git state. Branch and worktree commands did not reveal the stash. An independent review refused to call recovery complete while that entry remained unresolved.

During the review, another command accidentally created an emergency stash. The team had to establish exactly what each stash contained, which files had other preserved copies and who could authorise its disposition. The later stash remained unresolved until commit `1ca5b2d` contained its work and Richard authorised its disposal.

The replacement procedure uses named branches, recovery worktrees and explicit commits for planned handover. A stash is reserved for emergencies and remains visible as unfinished recovery work until checked and disposed of. [LFE-020](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md) keeps the incident; the [recovery procedure](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/RECOVERY_AND_BACKUP.md#visible-recovery-state) keeps the checks.

## Letting the workflow retire its own worktrees

The owner eventually wanted Codex to handle eligible local worktree retirement without asking for routine approval each time. That needed an explicit decision about permanent deletion. [PR #167](https://github.com/Richard-Gnitnub/tracktemplate/pull/167), merged on **13 October**, introduced **D-GOV-024**: Codex can make that bounded **Level 2** decision after accepted `main` contains the work and the prescribed evidence passes.

The process still checks exact identities, active use, committed history, local files, independent preservation and restore evidence before removing a specified worktree and obsolete local branch. Ambiguous or uniquely held material stays. Remote branch deletion and forced removal are outside this delegation. PR #167 changed the authority and workflow; **it did not itself delete a worktree**.

That is where the story stood in October. A completed PR can now start a retirement assessment, but it cannot supply the missing evidence by itself.

## Another kind of recovery problem

The same habit of setting a clear boundary appeared in the Phase 6 exporter. Early reviews found real problems with file descriptors, locks, recovery and diagnostics. Repairs followed. Later probes tried arbitrary Python interruptions between increasingly small steps, without demonstrating deletion, overwrite or corruption of published output. The repair cycle risked having no sensible end.

On **15 August**, decision **D-P6-004** defined a supported exporter failure model, retained the mandatory safety rules and specified how an operator should restart FreeCAD and retry after an abnormal interruption. Unsupported instruction-by-instruction interruption probes did not become automatic blockers; any proof of a required safety-rule violation still did. See [Phase 6 close-out](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE6_CLOSEOUT.md#phase-6-exporter-fault-model-clarification-panel) and [LFE-017](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md).

The repository records these episodes in detail. What it cannot supply is Richard's memory of the moment he realised that accepted code, the open PyCharm project and the active worktree were not necessarily in the same place. That part of the account is still to be written.

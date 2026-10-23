# When the agents went in circles

*Owner recollection, recorded 23 October 2026. Dates and decisions are checked against the repository where possible. The experience described here also comes from earlier conversations.*

## A lot of work, but not always progress

I was still learning how to manage coding agents. I knew what I wanted the finished railway software to look like. I didn't always know the best way to get there, and that was one reason I wanted agents to help.

By the end of July 2026, I felt the work was starting to go round in circles. I remember telling ChatGPT, "I felt like we were in a loop." An agent could complete one useful bit of development, then follow a test or review finding into another. Each job could look sensible on its own, even while the original problem remained unfinished.

## Asking for a Chief of Staff

I asked for something I called a Chief of Staff. I wanted it to stand back, look at the product vision and current phase, and work out which problem was worth tackling next. A technical agent could then do the engineering. I was trying to automate the routine work without having to tell every agent which file to read and which test to run.

We developed Continue alongside it. The idea was one bounded development cycle at a time: finish an eligible previous pull request, get protected `main` up to date, choose one authorised outcome, validate it and leave the new pull request as a draft. If there was no worthwhile authorised work, stopping was a proper result.

On 31 July I accepted the Level 3 decision that made the literal `$tracktemplate-continue` command the authority for that cycle. Even a natural-language request to carry on would not trigger it. I wanted the boundary to be deliberate.

## A repair limit that needed a memory

The first rules didn't make the loops disappear. During August, work around safe worktree retirement became tangled up with technical-writing checks. Some findings were valid, but correcting one could lead to another review, another finding and another attempt. I became quite prescriptive about what could happen next. That was expensive, and it took attention away from the job we'd started.

Continue already had a two-pass repair limit. What we learnt was that the allowance had to belong to the *named outcome*, even when Codex changed agent, chat or worktree. Starting a fresh conversation could not mean getting two more tries. A valid finding gave us evidence about what was wrong; it did not give the agent permission to keep repairing indefinitely.

Sometimes the correct outcome was to preserve the failed evidence, say what remained unresolved and stop. That took some getting used to.

## Letting the repository do its job

By September I was asking for shorter owner prompts. We'd spent a lot of time establishing repository rules, skills, recovery and review procedures. I didn't want to reproduce those instructions each time I asked Codex to do something. I wanted to give the intent, any new authority and the result I expected, then let the existing procedures deal with the method.

That's the distinction I now make. Chief of Staff helps when the next step is unclear or the work looks circular. Continue is a deliberate instruction for one authorised development cycle. Context recovery keeps the same decisions and limitations visible after an interruption. I still make the project decisions that belong to me.

## Checking the record

The [D-GOV-004 decision of 31 July 2026](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/history/phase-closeouts/PHASE5_CLOSEOUT.md#repository-driven-continuation-authority-panel) records the literal invocation, Level 1/2 boundary, separate review and two repair passes. The current [Chief of Staff](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/.agents/skills/tracktemplate-chief-of-staff/SKILL.md) and [Continue](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/.agents/skills/tracktemplate-continue/SKILL.md) skills describe how these roles now work. [Agent Workflows](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/AGENT_WORKFLOWS.md) owns their routing and context continuity.

The account of feeling stuck and the later lessons about over-prescriptive prompts come from the owner's conversations. This history does not add authority or change the project's current acceptance state.
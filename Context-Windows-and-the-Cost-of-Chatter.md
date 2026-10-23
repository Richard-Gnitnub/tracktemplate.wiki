# Context windows and the cost of chatter

*Owner recollection, recorded 23 October 2026. The September figures come from earlier session-log comparisons and repository evidence. They measure different things and should not be added together.*

## I thought more tokens meant more work

When the FreeCAD macro started hogging system resources, I was still copying and pasting different versions of code from LLM chats. The macro was growing, but the conversations kept changing direction. I could get something useful working, then lose part of the explanation or the earlier decisions when I started another chat.

I saw people using Claude and `CLAUDE.md`, and started looking at what OpenAI had. YouTube led me to Codex, MCP and coding-agent workflows. Some IBM AI lessons helped me understand how a software factory might work. I was learning all that while trying to make model railway geometry behave inside FreeCAD.

I began with Codex 5.6 Sol Max, then moved to Ultra. More work seemed to get done, but my usage went up sharply. At first I assumed that was the price of better reasoning. Later, when I was using Astra Ultra, I could burn through the allowance in three or four long turns. It was getting expensive.

## Teaching an agent where to look

I wanted the agents to remember what they were doing without dragging the whole conversation behind them. A context window can fill up with old output; a fresh agent can also arrive knowing nothing about the previous attempt. Neither is much good when a task spans days and has engineering decisions attached to it.

We started putting those decisions in the repository. `AGENTS.md` gives the short, always-on rules. The project plan, evidence and subject documents carry the facts. Context recovery makes an agent check that material, including live Git state, after an interruption. A chat summary helps it find its way back, but isn't allowed to overrule the repository.

Then I got interested in skills. I went on a bit of a rampage and made perhaps 25 or 30. Both ChatGPT and Codex initially warned me about loading too many instructions into context. A [Medium article by Plaban Nayak](https://nayakpplaban.medium.com/agent-skills-standard-for-smarter-ai-bde76ea61c13) helped me understand *progressive disclosure*.

The loading order is fairly straightforward: an agent first sees a skill's short name and description; it reads the full `SKILL.md` if the job calls for it; and it opens linked references or runs scripts only when needed. I'd initially muddled those levels when describing them. The distinction explained how a complicated project could have a sizeable skills catalogue without feeding every procedure into every turn. Many of those early skills ended up being useful, especially the documentation ones. The [Agent Workflows](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/AGENT_WORKFLOWS.md) document now spells out the routing.

## Ponytail, then Caveman

YouTube's recommendations eventually brought up ThePrimeagen. I noticed Ponytail first and more or less dismissed it. I thought it was aimed at writing tiny functions and avoiding unnecessary code. I was trying to produce railway geometry inside FreeCAD, not build an application from nothing. I've since put forward a [bounded Ponytail experiment](https://github.com/Richard-Gnitnub/tracktemplate/issues/204), but it remains a proposal.

Caveman caught my attention for a different reason. I hadn't appreciated how much an agent could spend *talking about* the work. The long progress reports, repeated explanations and reassuring commentary all used output tokens, even when nothing material had changed. I started asking for shorter reports and letting Chief of Staff and Continue carry the routine workflow. I still used Astra Ultra, but the allowance went further. At times I could work for roughly a day and a half instead of exhausting it in a handful of turns. That's my experience, not a controlled comparison of subscription costs.

## Looking at the numbers

We did examine the logs. In a review on 20 September, 52 later sessions covering 3,019 turns were compared with an earlier group of 291 sessions. Average **tool output** fell from about 208,700 to 131,300 tokens per session, a 37.1% reduction. That's a measured difference between cohorts, but they covered different mixes of models and work. It would be wrong to credit all 37.1% to Caveman. Tool responses were also a much bigger part of the recorded output than I'd first realised.

That led to a separate engineering change. [PR #81](https://github.com/Richard-Gnitnub/tracktemplate/pull/81) batched fresh repository inspections, kept the full output with hash checks, and returned a smaller result to Codex. Its controlled replacement fell from 1,298.6 to 198 output tokens per call, an 84.75% reduction. The comparable **projected** output per session fell 10.60%. Those are two different measurements, and neither measures the effect of Caveman prose alone.

One historical scan counted roughly **6.4 billion provider-reported tokens** across 301 sessions, including cached re-reads. That was usage, not a counter showing tokens saved. I have said we may have saved billions over time. That's my estimate of the cumulative effect, and we don't yet have a defensible total for it.

## Where that left us

We've ended up with a set of procedures that I hope can be reused for other software projects. The agents have routes for picking work, doing it, checking it and recovering when context gets lost. They also have a reason to stop. The current repository instruction is admirably blunt: "No material state transition = no user-facing progress message."

I wish I'd learnt that one earlier.

## Checking the record

The technical three-layer description follows [Anthropic's Agent Skills explanation](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) and TrackTemplate's own [Agent Workflows](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/AGENT_WORKFLOWS.md). The fresh-inspection figures and their limitations are in [PR #81](https://github.com/Richard-Gnitnub/tracktemplate/pull/81). The wider September session comparison and the account of costs come from the owner's earlier conversations and local log reviews; they are historical evidence, not a current acceptance or release decision.
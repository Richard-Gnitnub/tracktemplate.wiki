# When the macro outgrew itself

*Owner recollection, recorded 23 October 2026. The events described here predate or overlap the formal development programme. Some dates remain unconfirmed.*

## Too much macro, too much copying

The original FreeCAD macro was starting to hog system resources. I was also developing it through LLM chats, copying and pasting different iterations of much the same code into the macro. Keeping track of everything was becoming difficult.

Around that time, I noticed people using Claude and `CLAUDE.md`. I began looking at OpenAI’s Codex, watched several YouTube videos and found IBM’s AI lessons particularly useful. They helped me understand the idea of a software factory and how coding agents could follow a set of repository rules.

I was especially interested in context.

When I changed LLM sessions, earlier discussions and decisions could disappear from the context available to the model. Longer Codex sessions had a different problem: useful context seemed to get diluted as the work progressed. I’d experienced that while developing the macro, and I wanted more control over it.

That led me towards context persistence and recovery procedures. I wanted agents to pick up where they’d left off, understand the project rules and remember what they were supposed to be working towards.

## Learning the process as I went

The governance developed over time. I didn’t sit down at the beginning with a complete plan for how to manage coding agents.

I asked ChatGPT and Codex about creating lots of skills. Both advised against it, as I remember, because of concerns about filling the context window.

Later I read [Agent Skills: Standard for Smarter AI](https://nayakpplaban.medium.com/agent-skills-standard-for-smarter-ai-bde76ea61c13), by Plaban Nayak on Medium. Its account of *progressive disclosure* stuck with me. An agent could see a brief description of the skills available, load the instructions for a particular skill when needed, and only then read any additional references or use supporting scripts.

I went on a bit of a rampage creating skills.

Much of the early work involved documentation. I was developing the software and working out how to organise agentic development at the same time. The skills changed as we used them, and some became part of our regular workflow.

I started without an established software-development process for coding agents. I now have a collection of rules, skills and working procedures that I hope could be reproduced for other projects. Whether it can consistently help produce reliable software is something I still want to establish.

## Learning what output tokens cost

I didn't really understand output-token usage when I started. I used Codex 5.6 Sol at Max, and that seemed manageable. I moved to Ultra and felt more work was getting done, but my allowance was disappearing much faster. I assumed the two went hand in hand.

YouTube kept recommending things about MCP, agent workflows and the IBM material I'd been watching. Then ThePrimeagen's videos started appearing. I came across Ponytail first and more or less ignored it. From what I understood, it was concerned with keeping generated code short. I was recreating railway geometry and integrating it into FreeCAD, so that wasn't the problem I was most worried about.

Then I came across [Caveman](https://github.com/JuliusBrussee/caveman). That caught my attention. An agent could spend a remarkable number of tokens explaining what it had just done. None of those words went into the software or a commit. Caveman gave me a way to cut down the chat without trying to squash the code itself.

By then I was putting quite a lot of money into coding agents. Early on, I could sometimes burn through my usage allowance in three or four turns. I still use Astra Ultra a lot because it handles this work well, but I now use Caveman alongside the Chief of Staff and Continue workflows to control what gets done and how much gets said about it. I can still use up my Pro allowance in roughly a day and a half. That's a considerable improvement on what I was seeing before.

We did measure token use as we changed the workflow. Those comparisons matter to me because I could see the waste in the figures, as well as in the chat window. Looking back, I suspect Caveman and the other changes may have saved billions of provider-counted tokens across the project. The cumulative total is my estimate; the individual measurements are recorded, but we haven't isolated and added up Caveman's share.

## Checking the record

On 23 October 2026, TrackTemplate’s `main` branch contained **29 repository skills**. The current [AGENTS.md](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/AGENTS.md) and [skills directory](https://github.com/Richard-Gnitnub/tracktemplate/tree/main/.agents/skills) show the resulting structure.

The three-stage loading approach is documented in the [Agent Skills standard](https://github.com/agentskills/agentskills/blob/main/docs/home.mdx) and [OpenAI’s skill guidance](https://learn.chatgpt.com/docs/build-skills). The Medium article above is the one the owner recalls reading. These sources describe the skill-loading mechanism; they do not independently date each step in TrackTemplate’s early development.

The development notes also contain local token measurements. A September 2026 comparison found an earlier baseline of approximately 208,700 tool-output tokens per session and a later 52-session cohort averaging 131,300, about 37% fewer. Other tests of repository output handling measured substantial reductions in individual tool responses. These results cover several workflow changes, so they cannot establish Caveman's effect on its own.

A historical scan recorded billions of provider-counted tokens, including cached re-reads. That is a measure of usage, not a proven saving. The [Caveman project](https://github.com/JuliusBrussee/caveman) documents its conversational-output approach; [Ponytail](https://github.com/DietrichGebert/ponytail) addresses code output. The owner's account of discovering and using them comes from his recollection.


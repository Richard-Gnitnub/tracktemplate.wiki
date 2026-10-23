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

## Checking the record

On 23 October 2026, TrackTemplate’s `main` branch contained **29 repository skills**. The current [AGENTS.md](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/AGENTS.md) and [skills directory](https://github.com/Richard-Gnitnub/tracktemplate/tree/main/.agents/skills) show the resulting structure.

The three-stage loading approach is documented in the [Agent Skills standard](https://github.com/agentskills/agentskills/blob/main/docs/home.mdx) and [OpenAI’s skill guidance](https://learn.chatgpt.com/docs/build-skills). The Medium article above is the one the owner recalls reading. These sources describe the skill-loading mechanism; they do not independently date each step in TrackTemplate’s early development.
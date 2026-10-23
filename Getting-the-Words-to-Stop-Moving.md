# Getting the words to stop moving

*Owner recollection, recorded 23 October 2026. The repository links show the controls we eventually adopted. They do not prove that every document conforms to ASD-STE100.*

We had managed to stop Codex updating half the reference directory after every change. Then I found myself fighting something harder. Even when it only touched the right document, the meaning of its words could move about.

I was learning more about how language models generate text. They make predictions from patterns learned in language and the context they receive. I described the difference to myself as **AI using inference and people using imagination**. That is a simplification, but it captured what was bothering me. I was making an engineering decision about meaning. Codex could produce another perfectly plausible sentence without keeping that meaning fixed.

Sometimes it preferred a more elaborate phrase. Sometimes it swapped one technical word for another that sounded close enough. The result could be fluent and still be wrong for the railway, the code or the project rules. I dislike the expression *AI slop*, but I began to understand why people use it.

## Why I turned to Simplified Technical English

I wanted the documents to be readable and to mean the same thing each time we referred to a calculation, a component or a decision. **ASD-STE100 Simplified Technical English, Issue 9** seemed a good discipline for the canonical engineering prose. It places limits on vocabulary and writing structures, and we paired it with our own controlled project terminology.

Introducing that standard was painful. Telling an agent to follow Issue 9 did not make it do so. Codex could draft a paragraph, review it using another language-model judgement, replace a word, then find a new objection to the replacement. It would keep validating, rewriting and validating again. Even a terminology register could not stop a model proposing a fresh synonym that it thought sounded better.

It took a lot of usage and a fair amount of my own money. More frustratingly, I had to keep stepping in and telling Codex to stop. At one point I stopped bouncing the problem through ChatGPT and copying elaborate instructions into Codex. I gave the instruction directly: use the standard, write the required document, check the result against the source, make the authorised correction and move on. Stop inventing extra review stages.

## Reading the whole standard every time

There was a second cost. Agents kept reading the large Issue 9 document during routine writing work, even when a task concerned a small number of rules. That used time and context and did not guarantee a better review.

The repository records an August change to this approach. On **24 August 2026**, we recorded a targeted source-retrieval method: an index and local cache tied to the authorised Issue 9 source, with lookups for terms, rules and topics. The project register in **TERMINOLOGY.md** owns its technical nouns and verbs.

That lookup made access more manageable. It did **not** reduce the rules that apply, and an empty automated pre-check cannot certify good English. The official Issue 9 source still governs the linguistic review. We also keep the copyrighted standard out of the repository.

## The point where I put my foot down

The recurring problem was the review loop. A draft would come back with a finding, Codex would repair it, and the next pass would produce another set of words to revisit. The work was no longer converging. Some of the faults were genuine. Others were preferences, or fresh interpretations that changed the target halfway through the process.

The accepted workflow now has a finite route. The author identifies the document's purpose and controlled meaning, writes the bounded change and freezes the candidate. One independent Documentation Review returns a complete verdict and, where necessary, one complete set of exact corrections. After that the result is locked and subjected to deterministic validation. Another agent, CI run or publication step does not get to reopen the wording merely because it has another opinion.

A real technical defect can still block acceptance. That is different from endlessly polishing a sentence.

## What I think we gained

I think we've arrived at a method that can produce clearer, more reliable engineering documentation without consuming the entire development session. A term has one project owner; a decision has one authoritative record; and a review has a defined end. The intended meanings should be easier to follow between the prose, model and code.

I also hope controlled English will make the documents easier to translate, although we haven't validated any particular translation. Nor am I claiming that the repository as a whole has earned outside certification or ASD approval. That was never the point. I wanted to be able to read the documentation a month later and know what it was telling me.

The companion chapter, [[When-Every-Change-Became-a-Documentation-Job]], covers the earlier battle to stop every code change triggering a rewrite of the reference library.

## Checking the record

- [TT-DOC-001 Technical Documentation Profile](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/ENGINEERING_POLICY.md#tt-doc-001-tracktemplate-technical-documentation-profile): the normative Issue 9 scope and the finite write, review, correction, lock and validation route.
- [Agent workflow integration](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/AGENT_WORKFLOWS.md#tt-doc-001-workflow-integration): the Technical Author Lead, Documentation Review and final-validation boundaries.
- [Issue 9 local-source and lookup procedure](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/external/asd-ste100/README.md): source verification, targeted retrieval and why it cannot itself prove conformance.
- [Railway Terminology](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/TERMINOLOGY.md): the accepted, provisional and review-required term controls.
- [Learning from Experience, LFE-018 and LFE-019](https://github.com/Richard-Gnitnub/tracktemplate/blob/main/reference/LEARNING_FROM_EXPERIENCE.md): the August documentation and retrieval decisions.

*The costs and repeated interventions are my recollection. The linked records show the resulting procedures, not a measured saving or proof that every agent follows them every time.*
<!-- QC: PASS after 2 round(s) -->

# Post 12 — 2026-11-20 — article
**Angle:** The 7% of enterprises clearing every ROI marker share an approved platform and a designated owner, not a better model, which makes the move to production a configuration and ownership decision, not a technical one.

## Copy

### The 7% did not win on models

Most enterprises had a strong year with AI on paper. In the Wharton-GBK adoption study published in October, 80% of companies reported positive ROI and 28% called it strongly positive. Then the same researchers applied three tests at once: did the work produce measurable value, did it change an actual workflow, and did it align with how the company measures success. Seven percent cleared all three.

That number is the one worth sitting with. It is not a story about companies that failed to adopt. Adoption is nearly universal now. Gartner's CIO survey puts agent deployment at 17%, IBM counts 11% fully ready to scale, and a separate file-data study found 97% of enterprises have deployed or piloted agents. The agents are on. What separates the 7% from everyone else running the same models is not the models.

Look at what the Wharton-GBK data actually correlates with strong ROI, and the picture gets uncomfortable for anyone who spent the year chasing frontier capability. Companies standardized on one approved AI platform reported strong ROI at 50%, against 9% for everyone else. Companies with a designated chief AI officer hit 58%, against 24% without one. Departments measured on growth rather than efficiency landed at 35%, against 13%. None of those is a technical variable. Every one is a decision about structure.

Read in sequence, they describe the same move made three ways. Pick a platform instead of letting ten teams buy ten stacks. Name a person who owns the outcome instead of spreading accountability across a steering committee. Point the whole thing at a number the business already cares about. The 7% did not discover a better way to prompt. They decided who was in charge and what everyone would build on, and then they configured the rest against those two decisions.

This is where the year's governance announcements stop being noise and start to matter. The platforms spent the fall turning governance from policy into runtime infrastructure. The controls now ship with the license. The uncomfortable part, the part no vendor puts in a release note, is that a shipped control is not a configured control. An agent authority layer verifies nothing until someone maps your agents to your actual permissions. A spend cap caps nothing until someone attributes cost to a business unit instead of an API key. The platforms built the switches. They cannot tell you which position each switch should be in for your systems, because they do not know your systems.

That is the real reason so many agent programs stall before production. Gartner expects more than 40% of agentic AI projects to be canceled by 2027, and names the causes plainly: governance, ROI, and cost, not technical limits. Writer's survey found only 29% of companies seeing significant ROI from generative AI, even with individual productivity gains that ran as high as 5x. Individuals got faster. The enterprise did not, because nobody owned the configuration that would have turned a hundred local wins into one operational system.

For a CTO who turned agents on in 2025 and is now explaining to a board why nothing reached production, this reframes the problem in a useful way. The instinct is to go looking for a better model, a sharper vendor, a more capable agent framework. The data points somewhere cheaper and harder. The production winners did not buy their way past this. They made two organizational decisions and then did the configuration work those decisions implied: one platform, one owner, every control wired against their own CMDB, their own cost centers, their own approval paths.

That work is scopable. It is not a multi-year transformation and it is not a research bet. It is a sprint with a known shape: consolidate the stack onto the approved platform, name the person accountable for the outcome, and configure the governance controls the platforms already shipped so they actually govern your environment. The companies in the 7% did exactly this. The 93% mostly have the same licenses sitting unconfigured.

If you are staring at a budget line that keeps growing while production stays empty, the move is not another proof of concept. Rationalize onto one platform, name your owner, and configure the controls you already pay for against your own systems. Get in touch, and we will scope the sprint with you.

## Evidence used
- [E13]: the 80% positive / 28% strongly positive ROI figures and the 7% clearing all three markers (value, workflow, alignment).
- [E14]: Gartner 17% agent deployment and IBM 11% fully ready to scale.
- [E15]: 97% deployed or piloted agents.
- [E18]: the single-platform (50% vs 9%), designated CAIO (58% vs 24%), and growth-measured department (35% vs 13%) ROI splits, kept attached to the Wharton-GBK base.
- [E16]: Gartner forecast of over 40% of agentic projects canceled by 2027 for governance, ROI, cost, not technical limits.
- [E46]: only 29% see significant ROI from generative AI despite up-to-5x individual productivity gains (Writer 2026).
- Runtime governance controls shipping with the platforms referenced at the big-idea level (AI Passport authority layer, spend caps / cost attribution) drawn from [E1][E4][E50] as framing; no new figures stated.

## Design note
Lead image is a plain two-column comparison with no icons: left column "7% cleared all three" and the three structural splits as numbers, right column the same programs without an owner or a platform. Keep it monochrome and typographic so the numbers carry the piece.
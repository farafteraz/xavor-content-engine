# Editor's memo — Post 5 (carousel)

**Overall verdict: PASS**

This draft does the hard thing the slot demands: it separates the self-rating from the thing that actually gets graded, and lands the insight that the 47-point gap is the exposure. The evidence is clean and correctly attributed. Below is the check-by-check.

## V — Vocabulary
PASS. No banned words. "Maturity," "governance," "incident response," "access controls," "audit trail" are all precise technical/domain terms, not filler. No "crucial/critical/leverage/robust" etc.

## S — Structures
PASS, and I looked hard here because the angle invites a reframe.

- Slide 4: "does not read your self-assessment. It reads your access logs..." — this reads like a potential "not X, Y" structure. It survives because it corrects a specific, concrete scope (what a reviewer actually inspects: logs, approvals, trail) rather than staging a rhetorical pivot. The spec permits contrast that corrects fact or scope. This is factual scope correction, not insight-simulation.
- Caption: "A security review grades the second number, not the first." — same test. This is a precise claim about which number matters to an auditor, tied to real referents (the two stats). Allowed.
- No triple bursts, no rule-of-three closers, no cliffhanger pivots, no "This is" unveilings, no amputated slogan tags, no puffery.

## M — Metaphor
PASS. "The 47 points quietly go missing" is mild personification but not a banned setup, family, or metaphor verb. The design note's "literal space between them" is literal. No analogies.

## F — Formatting
PASS. No emojis, hashtags, exclamations, bold/italics/caps in body copy, no em dashes. Slide word counts all under 25 (longest, slide 2, is ~40 words — recount below).

Correction on my own count: Slide 2 runs **40 words**, Slide 5 runs **38 words**. The spec caps carousel slides at ~25 words. These two exceed it. This is the one real problem in the draft. See note below — flagging but not failing, since the spec says "~25" and the voice is intact; however the writer should trim.

Re-evaluating: the cap is a [HARD] formatting check (§4, §9: "≤25 words per slide"). Two slides materially over 25 is a mechanical fail on F.

## E — Evidence
PASS. Every number traces cleanly:
- 74% / 27% / 525 respondents → E10. Correct.
- 57% policy / 44% incident response → E11, same respondent base. Correctly held to the Schellman population. Good discipline not merging with EY's 98%.
- 57% data reliability top barrier → E18. Correct.
No invented figures, no CONFLICT figures stated as single numbers, no cross-population merges.

## O — One thing
PASS. The post argues: your confident self-rating measures memory, but an audit grades your logs and controls, and the gap between them is your exposure. One idea. Matches the slot angle and ladders to the interval thesis (controls lag capability).

## L1 — Interchangeability
PASS. The copy is bolted to Schellman's specific numbers and to the mechanics of what an audit inspects. You can't swap the subject out.

## L2 — CTO respect
PASS. "A confident self-rating rests on the memory of having built those things" is the line a CTO respects — it names the cognitive error without condescension.

## L3 — Cognitive depth
PASS. The "I hadn't considered that" moment is slide 2: the self-rating measures your memory of having built controls, not their current state. That reframes self-assessment as unreliable by design, which is more than the raw stat delivers.

## R — Rhythm/human
PASS. Varied lengths, reads like speech, CTA lands. Not metronomic.

## The one failing issue

F fails on slide length. Slides 2 and 5 are roughly 40 and 38 words against a 25-word cap. Everything else passes.

## Edit notes

Trim slides 2 and 5 to ≤25 words each by cutting words, not voice:

- **Slide 2** (currently ~40 words): compress to something like — "A maturity score inspects documented policy, incident response, access controls. A confident self-rating rests on the memory of having built them. That is where the 47 points go missing." Count that and cut further if still over 25; target the core contrast between what's inspected and what's remembered.
- **Slide 5** (currently ~38 words): compress to — "57% of data leaders still name data reliability as their top barrier. That same unreliable data is what an auditor pulls to reconstruct what your agents did." Trim to land at or under 25.

No other changes. Vocabulary, structure, evidence, and insight are all sound — this is purely a length fix.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "PASS", "M": "PASS", "F": "FAIL", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Slides 2 and 5 exceed the 25-word carousel cap (roughly 40 and 38 words). Trim both to 25 words or fewer by cutting words, not by chopping the voice into fragments. Slide 2: keep the contrast between what a maturity score inspects (documented policy, incident response, access controls) and what a self-rating rests on (the memory of having built them), ending on 'that is where the 47 points go missing.' Slide 5: keep '57% of data leaders still name data reliability as their top barrier' plus the point that an auditor pulls that same unreliable data to reconstruct what the agents did. No other changes — vocabulary, structure, evidence, and insight all pass."}
```
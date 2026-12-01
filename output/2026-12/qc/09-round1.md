# Editor's Memo — Post 9 "Your pilot didn't fail on the model. It failed on the data underneath."

## Overall verdict: FAIL

The evidence discipline is strong and the argument is sound, but the piece leans on the one structure the spec bans hardest — contrastive negation — and does so in the headline, the lede, and repeatedly in body copy. That is a mechanical FAIL on S. One vocabulary hit compounds it.

---

## Per-check results

**V — Vocabulary: FAIL**
- "What this reframes is the sequence, not the ambition." — "reframes" is itself a reframe verb, but the harder hit: §6.1 governs this. Flagging under S.
- Scanning §5: no delve/leverage/robust/etc. But the draft uses the *structure* of reframing as its organizing device. The one explicit banned-word-adjacent term is "reframes," which signals the §6.1 violation rather than a §5 lexical one. V passes on the literal banned list.

Correction: V is clean on the §5 list. PASS.

**S — Structures: FAIL.** Multiple contrastive-negation hits, including cross-sentence forms the spec explicitly polices:
- Headline: "Your pilot didn't fail on the model. It failed on the data underneath." — textbook "Not X. Y." across two sentences (§6.1). This is the single most prominent line in the piece.
- Angle line: "...because the data foundation cannot support them, not the model." — "Y, not X" (§6.1).
- "The named blockers in that research are not model quality. They are demos built to impress..." — cross-sentence "not X. Y." (§6.1).
- "These are not the opinions of skeptics. They are the self-assessments..." — cross-sentence reframe (§6.1).
- "The model performed. The foundation didn't hold." — contrastive pivot, dramatic two-beat (§6.1 / 6.3 flavor).
- "What this reframes is the sequence, not the ambition." — explicit reframe plus "Y, not X" (§6.1).
- "Here is the part most teams have not let themselves say out loud." — cliffhanger pivot (§6.5).
- "This is the most common shape of a stalled agent program..." — "This is" unveiling opener (§6.6).

The entire architecture is built on the banned move. The spec allows contrast only to correct a specific fact/number/scope — "the data cannot support them, not the model" is a thematic reframe, not a factual correction, so the exemption does not apply.

**M — Metaphor: FAIL (borderline, but at least one clear hit).**
- "it stopped behaving" / "the thing never ships" — colloquial, acceptable.
- "The cause sits upstream, in the pipes that feed it." — "pipes" as metaphor for data infrastructure; mild and arguably industry-literal (pipelines), lean toward acceptable.
- "the foundation didn't hold" / "the data layer comes first" / "carry an autonomous agent" — "foundation" is the slot's own framing and reads literal enough. "carry" is a mild metaphor verb but survives read-aloud.
- The real problem: "An agent is governance and reliability made active." — this is an "X is Y" abstract equation that functions as a metaphor-definition. Borderline. On its own I'd pass it. No single hard metaphor-family or banned-setup violation. **M: PASS** — I won't fail on M; the language is mostly literal.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics in body, no em dashes (checked: the piece uses periods and commas throughout, no "—"). Headline is sentence case. Word count is ~820, under 1,000.

**E — Evidence: PASS, with one note.** This is the draft's strength.
- 86-89% across McKinsey, Gartner, AI Governance Institute → [E16]. Correct, and blockers correctly attributed to E16's own list.
- 78% piloting / 14% production, 63/58/49 blocker ranking → [E17], correctly kept to the 650-leader base.
- 7% data completely ready, 1,574 leaders → [E19]. Correct.
- 77% average/poor/very poor → [E20]. Correct.
- 57% reliability / 76% governance not kept pace → [E18], kept to Informatica CDO base.
- No denominators merged, no composite claims, no CONFLICT figures stated as single numbers. The evidence table at the bottom shows deliberate base-population discipline. Clean.

**O — One thing: PASS.** The post argues exactly one thing: stalled agent pilots die on the data foundation, not the model. Matches the slot angle and ladders to "the interval has a location, and it is upstream of the model."

**L1 — Interchangeability: PASS.** The argument is specific to agents and data foundations (autonomous action at machine speed across disagreeing systems, inherited permissions). Swapping "agent" for "chatbot" breaks the "takes an action without a human in the loop" claim. Specific enough.

**L2 — CTO respect: PASS.** The content respects the reader. "A dashboard with bad data shows a wrong number and a human shrugs. An agent with bad data and inherited permissions takes an action..." is a genuine technical distinction a CTO would nod at. No vendor fluff.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment is clear: "An agent is governance and reliability made active" plus the dashboard-vs-agent contrast — the insight that the agent doesn't introduce a new data problem, it makes an existing, tolerated one actionable and accountable. That is the non-obvious turn.

**R — Rhythm/human: PASS.** Varied sentence lengths, real speech cadence, strong lede, CTA grows out of the final paragraph. Reads human. The only rhythm cost is that the reframe structures create a false-punchy two-beat feel in several spots — but that is an S problem, not an R problem.

---

## Edit notes

The piece is one structural pass away from shipping. The evidence, argument, and depth are all there. The job is to strip the contrastive-negation scaffolding without losing the thesis. The thesis survives perfectly well stated positively — the data foundation is where pilots die — so convert every "not X, Y" into a direct positive claim.

Specific fixes:

1. **Headline.** Replace "Your pilot didn't fail on the model. It failed on the data underneath." with a direct statement. Options: "Your stalled pilot is a data problem." or "The agent pilot died in the data layer." Lead with the subject, no negation.

2. **Angle/slot line** (metadata, but mirror it in copy): state it positively — "86-89% of agent pilots die in the move to production because the data foundation underneath them cannot carry an autonomous agent." Drop ", not the model" from the headline-level framing. You can still name the model as a misdiagnosis *inside* the body, because there the contrast corrects a specific diagnostic error — but do it as a claim, not a "not X. Y." beat.

3. **"The named blockers in that research are not model quality. They are demos built to impress..."** → Rewrite as a positive list: "The named blockers in that research are structural: demos built to impress rather than run, no agreed definition of success, governance arriving late, and no owner once the pilot ends." Delete the "not model quality" sentence entirely.

4. **"These are not the opinions of skeptics. They are the self-assessments..."** → "These are the self-assessments of the people running the programs." Delete the first sentence.

5. **"The model performed. The foundation didn't hold."** → Combine into one claim: "The model performed on the sample and failed on the system it was never shown." Or simply "The foundation underneath it was never ready."

6. **"What this reframes is the sequence, not the ambition."** → Kill "reframes." State it: "The problem is sequence. The deployment decision and the data decision are the same decision, and most programs make them in the wrong order."

7. **"Here is the part most teams have not let themselves say out loud. The data was never ready."** → Delete the cliffhanger setup; lead with the claim: "The data was never ready, and most teams know it." (The E19/E20 self-assessment numbers prove the "most teams know it.")

8. **"This is the most common shape of a stalled agent program..."** → Lead with the subject: "A stalled agent program almost always takes this shape, and it gets diagnosed wrong almost every time."

None of these cuts touch the evidence or the argument. The insight in paragraph 5 (dashboard vs. agent) is the keeper — leave it. After the rewrite, re-read the headline and the first line of every paragraph specifically for surviving "not X / Y" beats.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Strip all contrastive-negation structures (§6.1) and the cliffhanger/unveiling openers (§6.5, §6.6); the thesis survives stated positively. Specific fixes: (1) Headline: replace 'Your pilot didn't fail on the model. It failed on the data underneath.' with a direct positive claim, e.g. 'Your stalled pilot is a data problem.' or 'The agent pilot died in the data layer.' (2) Convert the angle framing from 'because the data foundation cannot support them, not the model' to a positive statement; keep the model-misdiagnosis point inside the body as a claim, not a 'not X. Y.' beat. (3) 'The named blockers in that research are not model quality. They are demos...' -> delete the negation sentence and state the list positively: 'The named blockers in that research are structural: demos built to impress rather than run, no agreed success definition, governance arriving late, and no owner once the pilot ends.' (4) 'These are not the opinions of skeptics. They are the self-assessments...' -> delete first sentence, keep 'These are the self-assessments of the people running the programs.' (5) 'The model performed. The foundation didn't hold.' -> collapse to one claim, e.g. 'The model performed on the sample and failed on the system it was never shown.' (6) 'What this reframes is the sequence, not the ambition.' -> remove 'reframes' and the negation: 'The problem is sequence. The deployment decision and the data decision are the same decision, made in the wrong order.' (7) 'Here is the part most teams have not let themselves say out loud. The data was never ready.' -> delete the cliffhanger setup, lead with 'The data was never ready, and most teams know it.' (8) 'This is the most common shape...' -> lead with the subject: 'A stalled agent program almost always takes this shape...'. Do not touch any evidence, denominator, or the dashboard-vs-agent insight in paragraph 5. After rewriting, re-scan the headline and the first sentence of every paragraph for surviving 'not X / Y' beats."}
```
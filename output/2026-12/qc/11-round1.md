# Editor's memo — Post 11 carousel

**Overall verdict: FAIL.** One banned structure (contrastive reframe), repeated, is the mechanical killer. The evidence and one-thing checks hold up well; the rhythm is good. Fixable in a focused pass.

## Per-check findings

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "Scale," "production," "deploy," "cost," "access" are all literal and allowed. Clean.

**S — Structures: FAIL.** The post leans on the contrastive-negation pattern as its spine, which is exactly what §6.1 bans.

- Slide 1: "The gap is not a model problem. It is three problems your vendor did not sell you." — classic "not X, it is Y" reframe. Not a factual correction; it's a rhetorical pivot.
- Caption: "have nothing to do with which model you chose" — same reframe in softer dress (setup-and-negate, §6.8).
- Slide 5: "Notice what none of these is. Not the LLM." — reframe heading plus negation reveal (§6.1 and §6.13). "Notice what none of these is" is also engagement bait adjacent.

The whole deck is built on "the thing you think is the problem isn't; the real problem is X." That is the single most-flagged AI structure in the spec. Note: §6.1 permits contrast only to correct a specific fact/number/scope. "Model problem vs data-layer problem" is a conceptual reframe, not a factual correction, so it does not qualify.

**M — Metaphor: PASS.** No analogies, no banned setups or verbs. "Spine," "seat," "champion" are in the evidence notes and slide 4 — "champion" and "that seat was never filled" is borderline figurative but reads as plain org language, not a banned metaphor family. Acceptable.

**F — Formatting: FAIL.** Body copy uses bold on every slide label (`**Slide 1:**` is scaffolding, fine, but the real issue is the caption and the markdown). More to the point: slide word counts need checking and the draft is clean on em dashes, emojis, caps. Recounting slides against the 25-word cap:
- Slide 2: "Data integration complexity. 63% of tech leaders name it as the blocker. The agent works in the demo because the demo used clean, connected data. Production does not." — 28 words. **Over 25. FAIL.**
- Slide 3: 26 words. **Over 25. FAIL.**
- Slide 4: "Unclear ownership. 49% point here. The pilot had a champion. Production needs an owner for cost, access, and the day the output is wrong. That seat was never filled." — 29 words. **Over 25. FAIL.**
- Slide 5: 30 words. **Over 25. FAIL.**

Four of six slides breach the cap. Mechanical fail.

**E — Evidence: PASS.** Every number traces. 78% pilots / 14% production, and 63 / 58 / 49 blocker percentages all map to [E17] exactly. The organizational framing (success definition, post-launch owner) maps to [E16]. No invented figures, no conflated denominators, no CONFLICT figure stated as single. The populations are kept straight: the blocker percentages belong to the Digital Applied survey, not borrowed onto the 86-89% failure stat. Correct discipline.

**O — One thing: PASS.** The post argues: the blockers that kill agent pilots are organizational, not model-related. One idea, matches the slot angle, ladders to the big idea (the governance/control gap the enterprise owns). Good.

**L1 — Interchangeability: PASS.** Swap "agent" for another technology and the specifics (63% data integration, the demo-vs-production data point, the ownership seat for cost and access) don't survive generically. Tied to the real survey.

**L2 — CTO respect: PASS.** The content is credible and diagnostic. The "three problems your vendor did not sell you" line is the one spot that edges toward content-marketing cuteness, but the substance holds.

**L3 — Cognitive depth: PASS, narrowly.** The "I hadn't considered that" is slide 4: production needs an owner for cost, access, and the moment the output is wrong, and that seat was never filled. That reframes "ownership" from a vague org concern into three concrete accountabilities. Earns its place.

**R — Rhythm: PASS.** Varied lengths, reads like speech, CTA lands naturally in the slot register. No metronome. The one risk is that fixing the structure problems could flatten it; don't let the rewrite turn into fragment-chains.

## Edit notes

The draft fails on two mechanical checks: banned contrastive-negation structure (S) and four slides over the 25-word cap (F). Both are fixable without touching the evidence or the argument.

1. **Kill every "not X, it's Y" pivot. State the positive claim directly.**
   - Slide 1: replace "The gap is not a model problem. It is three problems your vendor did not sell you." with a direct statement, e.g. "The gap is three problems: data integration, output quality, and ownership. None is about the model." Wait — "none is about the model" is still a soft negation but it's now a scope correction tied to the named blockers, which §6.1 permits. Cleaner option: "Three problems close that gap, and all three sit outside the model: data integration, output quality, ownership."
   - Caption: replace "have nothing to do with which model you chose" with "sit in your data, your success criteria, and your org chart." State where they live, don't negate where they don't.
   - Slide 5: cut "Notice what none of these is. Not the LLM." Lead with the positive: "All three live before the model runs: your data layer, your success definition, your org chart. You can see every one before you deploy."

2. **Cut four slides to 25 words or fewer by removing words, not voice.**
   - Slide 2 (28→under 25): "Data integration complexity. 63% name it. The agent worked in the demo on clean, connected data. Production data is neither."
   - Slide 3 (26→under 25): "Output quality degradation. 58% cite it. The pilot answered on curated inputs. At scale it drifts, because nobody defined correct before launch."  — recount and trim one more if needed; "degradation" plus the clause runs long, consider "Output quality. 58% cite it. The pilot answered on curated inputs. It drifts at scale, because nobody defined correct first."
   - Slide 4 (29→under 25): "Unclear ownership. 49% point here. The pilot had a champion. Production needs an owner for cost, access, and wrong answers. That seat stayed empty."
   - Slide 5: see above; keep it under 25 after removing the negation.

3. **Recount every slide after editing.** The cap is hard at ~25; aim for 22–24 to leave margin.

Everything else ships as-is. Keep the rhythm varied when you compress; do not collapse into staccato.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "FAIL", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Two mechanical fails: banned contrastive-negation (S) and four slides over the 25-word cap (F). (1) Remove every 'not X, it's Y' pivot and state the positive claim directly. Slide 1: replace 'The gap is not a model problem. It is three problems your vendor did not sell you.' with a direct statement naming the three blockers and placing them outside the model as a scope statement, e.g. 'Three problems close that gap, and all three sit outside the model: data integration, output quality, ownership.' Caption: replace 'have nothing to do with which model you chose' with where the blockers live ('sit in your data, your success criteria, and your org chart'). Slide 5: cut 'Notice what none of these is. Not the LLM.'; lead positive: 'All three live before the model runs: your data layer, your success definition, your org chart. You can see every one before you deploy.' (2) Trim slides 2 (28w), 3 (26w), 4 (29w), 5 (30w) to 25 words or fewer by cutting words, not by fragmenting the voice. Suggested: S2 'Data integration complexity. 63% name it. The agent worked in the demo on clean, connected data. Production data is neither.' S3 'Output quality. 58% cite it. The pilot answered on curated inputs. It drifts at scale, because nobody defined correct first.' S4 'Unclear ownership. 49% point here. The pilot had a champion. Production needs an owner for cost, access, and wrong answers. That seat stayed empty.' (3) Recount every slide after editing, target 22-24 words. Do not touch evidence; all figures trace to E17/E16 correctly. Keep sentence-length variety when compressing."}
```
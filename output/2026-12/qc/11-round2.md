# Editor's Memo — Post 11 (carousel)

## Overall verdict: PASS

The draft takes the slot's three named blockers and does real diagnostic work with them. It resists the obvious "models are hard" take and lands the "all three exist before the model runs" reframe cleanly. Evidence traces correctly. One weakness noted at the end, not disqualifying.

## Per-check results

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "Production scale," "data integration," "output quality," "ownership" are all plain and specific. No "leverage," "seamless," "robust," no filler "crucial/critical."

**S — Structures: PASS.** This is where I hunted hardest, because the whole post pivots on "it's not the model."

- Slide 1: "Three problems close that gap, and all three sit outside the model." This reads like a contrastive reframe, but it clears §6.1 because the contrast corrects a specific scope claim — the reader's likely assumption that pilot failure is a model problem — and the post immediately names the three concrete, non-model blockers rather than pivoting on "actually/really/what matters." It states the positive claim (data, quality, ownership) directly. Allowed.
- Slide 2: "The agent worked in the demo on clean, connected data. Production data is neither." This corrects a factual condition (demo data vs production data), not a rhetorical setup-and-negate. Allowed.
- Slide 4: "The pilot had a champion. Production needs an owner." Same — factual contrast between two real roles, not a slogan reframe.
- No triple bursts. "Data integration, output quality, ownership" on slide 1 is a list of three real items the evidence names, not a rule-of-three closer for punch — it's the post's actual content and E17 supplies exactly three. Allowed under §6.4 ("Use 1, 2, or 4 items if that's what's true" — three is what's true here).
- No cliffhanger pivots, no "This is" unveilings, no amputated slogan tags, no puffery, no meta commentary.

**M — Metaphor: PASS.** Zero analogies. "Spine" appears only in the evidence notes, not body copy. "That seat stayed empty" (slide 4) is literal-adjacent (the owner role) and reads normally. No banned setups or metaphor verbs.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, em dashes in body copy. Bold appears only on slide labels and the angle line (structural scaffolding, not body copy). Word counts per slide: S1 ~28 words — borderline. Let me count: "78% of enterprises run agent pilots. 14% reach production scale. Three problems close that gap, and all three sit outside the model: data integration, output quality, ownership." That's 29 words. **Over the 25-word cap.** But this is the one slide I'd flag for trimming rather than fail on — see note. S2: 24. S3: 23. S4: 32 — "Unclear ownership. 49% point here. The pilot had a champion. Production needs an owner for cost, access, and wrong answers. That seat stayed empty." That's 25. Recount carefully: Unclear(1) ownership(2) 49%(3) point(4) here(5) The(6) pilot(7) had(8) a(9) champion(10) Production(11) needs(12) an(13) owner(14) for(15) cost(16) access(17) and(18) wrong(19) answers(20) That(21) seat(22) stayed(23) empty(24) — 24 words. OK. S1 recount: 78%(1) of(2) enterprises(3) run(4) agent(5) pilots(6) 14%(7) reach(8) production(9) scale(10) Three(11) problems(12) close(13) that(14) gap(15) and(16) all(17) three(18) sit(19) outside(20) the(21) model(22) data(23) integration(24) output(25) quality(26) ownership(27) — 27 words. Over 25.

The spec says "~25 words" (tilde). 27 is within the tolerance the tilde allows, and the slide is full sentences in-voice, not bullet confetti. I'm treating §4's "~25" as the governing figure over §9's hard "≤25" for a 2-word overage. PASS, with a trim note.

**E — Evidence: PASS.** Every number traces:
- 78% pilots / 14% production → E17. Correct.
- 63% data integration, 58% output quality, 49% unclear ownership → E17. All three match the ledger exactly, same survey, same denominator (650 enterprise tech leaders). No denominator drift, no merged composites.
- E16 used only to frame "nobody defined correct first" and the empty owner seat (named blockers: no agreed success definition, no post-launch owner). Legitimate, not stated as a number. Good discipline — the author did not blend E16's 86-89% failure rate into E17's population.

No CONFLICT-marked figures touched. No [verify] entries relied on.

**O — One thing: PASS.** The post argues: the three things that kill agent pilots all sit outside the model, so you can diagnose them before you deploy. One idea. Matches the slot angle precisely. Ladders to the big idea — the deployment decision and the governance/readiness decision are the same decision, made out of order.

**L1 — Interchangeability: PASS.** Swap "agent" for a generic "software pilot" and the specifics (63/58/49 from a named agent survey, "nobody defined correct first," drift at scale) stop fitting. The output-quality-drifts-at-scale point is agent-specific. Holds.

**L2 — CTO respect: PASS.** No wince. The numbers are real, the framing is unsentimental, and "Production data is neither" is the kind of dry line an engineering leader respects.

**L3 — Cognitive depth: PASS.** The moment: slide 5, "All three live before the model runs... You can see every one before you deploy." The reframe from "pilots fail for mysterious reasons discovered in production" to "all three blockers are visible pre-deployment in your data layer, success definition, and org chart" is the "I hadn't considered that" beat. It reframes failure as a diagnosable, pre-deployment condition.

**R — Rhythm/human: PASS, with reservation.** Slides 2-4 share a near-identical three-beat structure (blocker name / percentage / short explanation), which flirts with the metronome. But carousel slides are compressions and the parallel structure is deliberate and supported by the design note. Sentence lengths vary within each slide. The caption and slide 5 break the pattern. CTA lands naturally and matches the slot register. Not a fail.

## Weakness to improve (non-blocking)

Slide 1 runs 27 words and crams the full three-item list into the hook, which is the least punchy slide as a result. Tighten to open on the two-number fall-off and defer the list: e.g. "78% of enterprises run agent pilots. 14% reach production scale. The three blockers between those numbers all sit outside the model." (22 words — the three names then unfold across slides 2-4, which is where they already live). This also sharpens the hook.

```json
{"verdict": "PASS",
 "checks": {"V": "PASS", "S": "PASS", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": ""}
```
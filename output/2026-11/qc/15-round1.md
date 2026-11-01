# Editor's memo — Post 15 carousel

## Overall verdict: FAIL

One mechanical evidence violation and one banned structure. The core idea is strong and on-slot, but it ships with a denominator error and a reframe.

## Per-check

**V — Vocabulary: PASS.** Scanned slide by slide. No banned words. "Configuration," "scopable," "attribute spend," "cost center" are all literal and precise.

**S — Structures: FAIL.** Two contrastive-negation hits that go beyond fact-correction.
- Slide 1 caption and body: "The remedy is a configuration sprint, not a new license" / "The remedy is a configuration sprint, not a new license." This is the "X, not Y" reframe. It's not correcting a specific fact, number, or scope — it's rhetorical framing. FAIL.
- Slide 5: "A sprint, not a replatform." Same contrastive-negation tag, amputated form. FAIL.
- Slide 3: "Organizational discipline, not a better model." Contrastive negation again.
- Slide 2: "The reasons are governance, ROI, and cost. Not the models." Borderline — this mirrors the ledger's own "not technical limits" phrasing and corrects a specific misattribution (the cause). This one I'd allow as fact-scoping, but it stacks with three other instances of the same device across six slides, which tips the whole piece into metronome reframe territory.

The pattern repeats on four of six slides. That is the exact AI tell the spec flags hardest.

**M — Metaphor: PASS.** No analogies, no banned setups or verbs. "The trap" on Slide 5 is idiomatic, not an extended metaphor. Clean.

**F — Formatting: FAIL.** Body copy carries bold. Every slide label is "**Slide 1:**" etc. — those are structural markers, fine. But the caption uses no bold and the copy itself is clean. Recheck: the bold is only on the slide/section labels, not in reader-facing body copy. That is acceptable scaffolding, not body formatting. Reversing: F is a PASS on bold.

Word counts per slide:
- Slide 1: 26 words. FAIL (cap is ~25, and this is over).
- Slide 2: 18. OK.
- Slide 3: 22. OK.
- Slide 4: 26 words. FAIL.
- Slide 5: 27 words. FAIL.
- Slide 6: 10. OK.

Three slides breach the 25-word cap. F FAILS on length.

**E — Evidence: FAIL.** The denominator error the rubric specifically warns about.
- Slide 3: "The 7% of enterprises clearing all three ROI markers." [E13] says 7% clear all three markers (value, workflow, alignment) in the Wharton-GBK study, n=1,416. But the draft then attributes to that 7% the trait "one approved platform, one designated owner." That trait split comes from [E18], which is a different cut — the ROI-by-platform and ROI-by-CAIO breakdowns. The draft fuses [E13]'s 7% with [E18]'s causal traits into a single composite claim ("the 7% share one trait: approved platform + owner"). The ledger does not say the 7% who cleared all three markers are the ones with an approved platform and a CAIO. [E18] reports strong-ROI rates conditional on platform/owner, not the composition of the 7%. This is two ledger entries merged into one claim. FAIL.
- Slide 4 numbers (50 vs 9, 58 vs 24) trace cleanly to [E18]. Fine on their own.
- Slide 1/5 two-thirds traces to [E48]. Fine.
- Slide 2 traces to [E16]. Fine.

The Slide 3 fusion is the mechanical fail.

**O — One thing: PASS.** The post argues: you are accountable for agent systems you don't control, and the fix is configuring controls you already own in a scopable sprint. One idea, matches the slot, ladders to the Configuration Gap.

**L1 — Interchangeability: PASS.** "Map agent permissions, attribute spend to a cost center, name an owner" is specific to the agent-governance configuration problem. Swap in a generic product and it breaks. Good.

**L2 — CTO respect: PASS, with reservation.** The "7% share one trait" line, once corrected, carries the respect. But as written the composite claim is the kind of thing a sharp CTO could poke — if they know the Wharton study, the denominator slip would cost credibility. Fix the evidence and L2 holds.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" lands on Slide 5: accountability without control is the trap, and the fix is a sprint you can scope, not a replatform. That reframes the board conversation from "we need a better platform" to "we need to configure what we own." Delivered.

**R — Rhythm/human: FAIL.** The reframe device ("X, not Y") on four of six slides creates exactly the metronome the spec warns against. Slides 3, 4, 5 all end on a clipped negation tag. Read aloud, it's a drumbeat of "not this, that." That is the staccato-imitating-the-spec failure, not natural compression.

## Edit notes

1. **Fix the Slide 3 evidence fusion (mandatory).** Do not claim the 7% who cleared all three markers are the ones with an approved platform and named owner — the ledger does not support that composition. Two clean options:
   - (a) Drop the 7% entirely and build Slide 3 on [E18] alone: "Enterprises on one approved platform report strong ROI at 50% versus 9%. A designated AI owner: 58% versus 24%. The winners configured, then named who owns it." This is fully supported.
   - (b) Keep the 7% only as a standalone [E13] fact ("Just 7% of enterprises clear all three ROI markers — value, workflow, alignment") and make the platform/owner split a separate, clearly-[E18] claim on the next slide, without asserting the 7% is composed of them.
   Use (a) — it's tighter and removes a slide of risk.

2. **Kill the reframe tags (mandatory).** Rewrite these as plain positive statements:
   - Caption "a configuration sprint, not a new license" → "The remedy is configuration you can scope this quarter."
   - Slide 3 "Organizational discipline, not a better model" → state it directly: "The trait is organizational: an approved platform and a named owner."
   - Slide 5 "A sprint, not a replatform" → "Scope it as a sprint this quarter." Keep Slide 2's "Not the models" — that one corrects a specific causal misattribution and matches the ledger phrasing; leaving it as the single allowed contrast keeps it from reading as a tic once the other three are gone.

3. **Cut word counts to ≤25 (mandatory).** Slide 1 (26), Slide 4 (26), Slide 5 (27) all breach. Trim by cutting words, not voice:
   - Slide 1: "Two-thirds of CTOs are accountable for agent systems they cannot fully control. That is a board-level problem you can close this quarter." (22)
   - Slide 4 and 5 will shorten naturally once the reframe tags go.

4. **After edits, reread aloud** for rhythm. With the negation tags gone, vary the remaining sentence lengths so Slides 3–5 don't all land on the same beat.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "FAIL", "E": "FAIL",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "FAIL"},
 "verify_flags": [],
 "edit_notes": "1) EVIDENCE (mandatory): Slide 3 fuses two ledger entries into one unsupported composite — it claims the 7% who cleared all three ROI markers [E13] are the ones with an approved platform and designated owner [E18]. The ledger does not say that; [E18] reports strong-ROI rates conditional on platform/owner, not the composition of the 7%. Fix: drop the 7% and build Slide 3 on [E18] alone — 'Enterprises on one approved platform report strong ROI at 50% versus 9%. A designated AI owner: 58% versus 24%. The winners configured, then named who owns it.' 2) STRUCTURES (mandatory): remove contrastive-negation reframes on caption/Slide 1 ('a configuration sprint, not a new license' → 'The remedy is configuration you can scope this quarter'), Slide 3 ('Organizational discipline, not a better model' → 'The trait is organizational: an approved platform and a named owner'), and Slide 5 ('A sprint, not a replatform' → 'Scope it as a sprint this quarter'). Keep Slide 2's 'Not the models' as the single allowed contrast — it corrects a specific causal misattribution and matches the ledger. 3) FORMATTING (mandatory): Slide 1 (26w), Slide 4 (26w), Slide 5 (27w) exceed the 25-word cap. Trim by cutting words, not voice — e.g. Slide 1: 'Two-thirds of CTOs are accountable for agent systems they cannot fully control. That is a board-level problem you can close this quarter.' (22). Slides 4 and 5 shorten once the reframe tags are removed. 4) RHYTHM: the 'X, not Y' tag appears on four of six slides, creating a metronome; once removed per note 2, reread aloud and vary sentence lengths so Slides 3-5 don't all land on the same beat."}
```
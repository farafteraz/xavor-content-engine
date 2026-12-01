# Editor's Memo — Post 3 (carousel)

**Overall verdict: FAIL** (one hard structure violation; one evidence drift to confirm).

---

## Per-check results

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "AI-first," "workload," "attribute," "FinOps" are all precise and allowed.

**S — Structures: FAIL.** Two contrastive-negation / setup-and-negate hits, both outside the permitted fact-correction carve-out:

- Slide 3: "The overrun is not a surprise. The inability to say where it came from is." This is the "not X, it's Y" reframe spread across two sentences — exactly the cross-sentence disguise §6.1 names. It is not correcting a specific fact, number, or scope; it is a rhetorical pivot for emphasis.
- Slide 4: "Managing a bill and attributing it to an agent are two different jobs." This is a softer version of the same move (X and Y are not the same thing), functioning as a setup-and-negate turn. Borderline, but combined with Slide 3 it confirms the pattern is a habit, not an accident.

One clear hit fails the check. Slide 3 is the unambiguous one.

**M — Metaphor: PASS.** No analogies, no banned setups or verbs. "Every dollar has a name on it" is literal attribution language, not metaphor.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, em dashes. Bold appears only on slide labels and the angle line (scaffolding, not body copy). Slide word counts all under 25 (highest is Slide 2 at ~24). Caption is 3 sentences. Clean.

**E — Evidence: FAIL (one item to resolve).**

- Slide 1 → E25: "GPU spend is the top FinOps concern for AI-first companies this year." Supported. ✓
- Slide 2 → E26: 23,000 clusters, ~5% utilization. Supported. ✓
- Slide 3 → E27: 73% exceeded projections. Supported. ✓
- Slide 4 → E23: "98% of teams now manage AI spend, up from 31% two years ago." Here is the drift. E23 reads: "98% of teams now manage AI spend, up from 63% (2025) and 31% (2024)." The survey is the 2026 State of FinOps. The honest year-over-year lift the headline figure describes is 63% → 98% (one year). The draft reaches back to the 2024 baseline (31%) and labels it "two years ago" to manufacture a bigger jump. Every number is individually real, but attaching the 98% (a 2026 figure) to the 31% (2024) as a clean "up from" skips the intervening 63% and presents a two-year span as if it were the stat's native comparison. The draft's own evidence note admits the move: "Used the 2024 baseline from the same ledger entry to keep the lift accurate." That is the opposite of accurate — it's the more dramatic framing, not the truer one. **Flagging for correction, not kill**: the fix is trivial (use 63%, one year).

The caption claim "The bill arrives by cluster, not by workload" is an interpretive statement, not a ledger fact, but it's a reasonable characterization of E26's cluster-level billing and does not assert a number. Acceptable.

**O — One thing: PASS.** The post argues: most buyers cannot attribute AI cost to the agent that incurred it. Single idea, matches the slot angle, ladders to the interval (cost is the interval on the board's line).

**L1 — Interchangeability: PASS.** The specifics (23,000 Kubernetes clusters, ~5% utilization, GPU-hour billing, agent-level attribution) are grounded in this cost problem and do not survive a swap to a generic service. "You pay for the hour the card is on, not the work it did" is specific to GPU billing.

**L2 — CTO respect: PASS.** No vendor cringe. The numbers are ones a FinOps lead already recognizes, framed at the right altitude.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" lands on Slide 4's real point (once de-structured): managing the bill and attributing it to an agent are different jobs, and 98% of teams do the first. The reframe between overrun and attribution (Slide 3) is the intended depth — the problem is not the overspend, it's the inability to source it. That insight is right; it just needs to be stated as a direct claim rather than a negation.

**R — Rhythm/human: PASS.** Reads like compressed speech, varied line lengths, CTA lands naturally. No metronome, no throat-clearing. Slide 2's second sentence is the strongest line in the deck.

---

## Edit notes

Two fixes, both small; the draft's spine is sound.

1. **Slide 3 — kill the cross-sentence reframe (§6.1).** Replace "The overrun is not a surprise. The inability to say where it came from is." with a direct statement of the same insight. Suggested: "73% of organizations exceeded their AI cost projections in 2026. Few can say which agent or workload drove the overrun." That keeps the real point (the sourcing gap, not the overspend) without the "not X, it's Y" turn.

2. **Slide 4 — fix the evidence framing (E23).** Change "up from 31% two years ago" to the one-year lift the figure actually describes: "up from 63% last year." Then restate the insight as a positive claim rather than the "two different jobs" setup-and-negate. Suggested: "98% of teams now manage AI spend, up from 63% last year. Managing the bill is not the same as knowing which agent ran it up." If you want to be fully clean of the §6.1 pattern on this slide too, go further: "98% of teams now manage AI spend, up from 63% last year. Almost none can trace a line item to the agent that caused it." Delete the self-incriminating line in the evidence note.

Nothing else needs to move. After these two edits the deck passes.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "FAIL",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Slide 3: remove the cross-sentence contrastive-negation reframe ('The overrun is not a surprise. The inability to say where it came from is.'). Replace with a direct claim, e.g. '73% of organizations exceeded their AI cost projections in 2026. Few can say which agent or workload drove the overrun.' Slide 4: fix E23 drift. The draft uses the 2024 baseline (31%) labeled 'two years ago' to inflate the lift; E23's native year-over-year comparison is 63% (2025) to 98% (2026). Change to 'up from 63% last year.' Then replace the setup-and-negate line 'Managing a bill and attributing it to an agent are two different jobs' with a positive claim, e.g. 'Almost none can trace a line item to the agent that caused it.' Delete the evidence-note sentence 'Used the 2024 baseline from the same ledger entry to keep the lift accurate' — the 2024 baseline is the less accurate framing, not the more accurate one."}
```
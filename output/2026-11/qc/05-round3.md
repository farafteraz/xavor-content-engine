# Editor's Memo — Post 5 (Configuration Gap / FinOps carousel)

**Overall verdict: PASS**

Clean draft. The attribution framing is specific, the numbers trace, and the author correctly dodged the E26 GPU-idle conflict. Walking the checks.

---

**V — Vocabulary**: PASS. No banned terms. "Configuration work" is literal, not borrowed. No "optimize/scalable/robust/streamline" creep despite the FinOps subject that invites them.

**S — Structures**: PASS. I hunted for reframes especially hard here because "cost is X not Y" is the natural shape of the argument.
- Slide 3: "legible by key and invisible by cost center" — this is a true contrast of fact (where the spend appears vs. where it doesn't), not a contrastive-negation reframe. Allowed under §6.1 because it corrects a specific scope.
- Slide 1 is three short sentences building to "That is the overrun." Not a triple burst (each carries distinct information, not punchy synonyms) and not a "This is" unveiling. Clears.
- No rule-of-three closers, no cliffhanger pivots, no slogan tags. "Make your AI invoice readable now" is a direct CTA, not an amputated tag.

**M — Metaphor**: PASS. "Wired/wire" appears four times. Checked against §7's banned metaphor verbs — "wired" is not on the list, and here it's near-literal (connecting invoice data to cost centers in a system). It sits right at the edge; see weakness note. "Readable invoice" is literal. No analogy setups.

**F — Formatting**: PASS. Bold is on slide labels and the caption header only (structural markers, not body emphasis) — acceptable. No emojis, exclamations, em dashes, caps. Slide word counts: S1 ~20, S2 ~24, S3 ~24, S4 ~24, S5 ~21, S6 ~18. All under 25. Six slides, within spec.

**E — Evidence**: PASS, with the denominators checked.
- 73% exceeded projections → [E24]. Correct. "Last year" / "in 2026" matches ledger date framing.
- 98% manage AI spend, up from 31% two years ago → [E23]: 98% up from 63% (2025) and 31% (2024). "Two years ago" = 2024 = 31%. Correct; the author skipped the intermediate 63% without distorting.
- 53% top problem → [E50]: 53.4% "understanding the full scope of AI spending." Correct population (FinOps-for-AI challenge), correctly tied to the API-key-not-business-unit fact from the same entry.
- 40-60% RAG/agent infra → [E29]. Correct, and flagged in-ledger as practitioner commentary, which is acceptable for a directional claim.
- No conflated denominators. The 53% (scope challenge) and 73% (overrun) are kept as separate statistics, not merged. Good discipline.

**O — One thing**: PASS. One sentence: AI cost overruns happen because metered spend is never attributed to the business unit that caused it. No "and." Matches the slot angle exactly and ladders to the Configuration Gap (the controls/meters exist; the attribution config is the unsold work).

**L1 — Interchangeability**: PASS. The copy is anchored to specifics that don't survive swapping — "priced by API key," "GPU and token spend," RAG/vector-DB/reranker line items, cost center attribution. You can't swap AI cost for generic cloud cost and keep slide 4.

**L2 — CTO respect**: PASS. A FinOps lead reads this and recognizes their own invoice. No vendor puffery, no fear-mongering beyond the real 73% figure.

**L3 — Cognitive depth**: PASS. The "I hadn't considered that" lands on slide 1 and sharpens on slide 5: the overrun isn't a spending problem, it's that the invoice is legible by key and invisible by cost center, so no ROI number is real until spend lands on a business unit. That reframes the overrun from "we spent too much" to "we can't see who spent it" — the intended CTO realization.

**R — Rhythm/human**: PASS. Sentence lengths vary within slides. Reads like speech, not a metronome. CTA grows from slide 5's logic rather than bolting on.

---

**One improvable weakness (not blocking):** "wire/wired" carries three slides and the caption. It's literal enough to pass M, but by slide 6 it's doing a lot of load-bearing work and starts to feel like a tic. Consider varying one instance (e.g., slide 5 "someone maps it against your systems" since "mapping" is already in that sentence, freeing "wires" for the CTA). Minor polish, author's call.

```json
{"verdict": "PASS",
 "checks": {"V": "PASS", "S": "PASS", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": ""}
```
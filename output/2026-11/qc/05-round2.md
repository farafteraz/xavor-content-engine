# EDITOR'S MEMO — Post 5 (carousel, cost territory)

## Overall verdict: FAIL

The draft is clean on vocabulary, metaphor, formatting, and evidence. It dies on S (banned structure), and that same device weakens the argument's framing. One mechanical FAIL ends it.

---

## Per-check results

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "FinOps," "RAG," "GPU," "token," "API key" are precision, allowed. No filler-matter words ("crucial," "critical").

**S — Structures: FAIL.** The slot's own angle carries the contrastive-negation pattern, and the draft imports it verbatim into the Angle line: "The AI cost overrun is a configuration failure, not a spending failure." That is the "X is not Y, it's Z" reframe (§6.1), which applies even though it's in the angle label. More consequentially, the caption runs the same move across sentences:

> "The spend wasn't reckless. It was unreadable."

That is textbook contrastive negation — negate the expected read, pivot to the "real" one. It is not correcting a specific fact, number, date, or scope, so it does not qualify for the §6.1 exception. One clear hit fails the check; this is two.

**M — Metaphor: PASS.** No analogies, no banned setups or verbs. "Unreadable / legible / invisible" are literal descriptions of an invoice, not metaphor. "Lands on a business unit" is borderline but reads as plain accounting language, not a metaphor family. Acceptable.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, em dashes. Bold appears only on slide labels and the angle header, which is scaffolding, not body copy. Slide word counts all under 25 (longest, slide 4, is ~23). Six slides, within spec.

**E — Evidence: PASS.** Every figure traces cleanly.
- 73% overrun → [E24]. Correct.
- 98% manage AI spend, up from 31% two years ago → [E23] (98% from 63% in 2025, 31% in 2024). "Two years ago" = 2024 = 31%. Accurate.
- 53% top problem "understanding full scope of AI spend" + invoice by API key → [E50] (53.4%). Correct, and the API-key framing is in the ledger entry itself.
- 40-60% RAG/agent infra, often unattributed → [E29]. Correct.
- The writer correctly withheld [E26] to avoid the GPU-idle CONFLICT. Good discipline. No invented specifics, no merged composites, no CONFLICT figure stated as a single number.

**O — One thing: PASS.** The post argues: AI cost overruns happen because metered spend is never attributed to a business unit. One idea, ladders directly to the Configuration Gap big idea (controls exist, configuration against your cost center does not). Matches the slot.

**L1 — Interchangeability: PASS.** The copy is specific to AI/GPU/token spend and the API-key-vs-cost-center mechanic. Swap in "cloud spend" generically and the RAG/agent-infra and token-attribution specifics break. It holds.

**L2 — CTO respect: PASS.** A FinOps lead would not wince. The invoice-by-API-key observation is concrete and true to their daily reality.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment lands on slide 5: "No ROI number is real until GPU and token spend lands on a business unit." That reframes the overrun as an attribution precondition for ROI, not a spending-discipline problem. Genuine.

**R — Rhythm/human: PASS, with one weakness.** Slide 1 is a three-beat fragment chain ("priced by API key / owned by a business unit / nobody wired the two together") that edges toward staccato, but it resolves into a real sentence and reads like speech. Varied lengths elsewhere. Not a fail. Caption's two-sentence pivot is the rhythm problem, but that's an S issue, graded above.

---

## Edit notes

The draft is one rewrite away from shipping. Fix the contrastive-negation device in two places; leave everything else intact.

1. **Caption.** Kill "The spend wasn't reckless. It was unreadable." Replace with a direct statement that leads with the positive claim and keeps the specificity:
   > "Last year 73% of enterprises blew past their AI cost projections. The invoices were priced by API key and never mapped to the business unit that caused the spend. You cannot control a cost you cannot attribute."
   This removes the negate-then-pivot and states the mechanism outright.

2. **Angle header.** The label "a configuration failure, not a spending failure" is the same banned pattern. Rewrite to a direct claim for the internal header:
   > "Angle: AI cost overruns are an attribution failure. Metered spend that never maps to a business unit guarantees a surprise invoice."
   (If the angle label is considered scaffolding rather than body copy, this is still worth fixing so the pattern doesn't leak back into any slide on a later pass.)

3. **Do not touch** slides 1-6, the evidence set, or the design note. Slide 1's fragment opener is within rhythm tolerance; leave it. The [E26] withholding decision is correct — keep it out.

No new evidence needed. The insight, the one-thing discipline, and the CTA are all working.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Fix two instances of banned contrastive negation (§6.1). (1) Caption: delete 'The spend wasn't reckless. It was unreadable.' Replace with a direct statement, e.g.: 'Last year 73% of enterprises blew past their AI cost projections. The invoices were priced by API key and never mapped to the business unit that caused the spend. You cannot control a cost you cannot attribute.' (2) Angle header: 'a configuration failure, not a spending failure' is the same X-not-Y pattern; rewrite to a direct claim, e.g.: 'AI cost overruns are an attribution failure. Metered spend that never maps to a business unit guarantees a surprise invoice.' Do not change slides 1-6, the evidence set, or the design note. Keep [E26] withheld. No new evidence required."}
```
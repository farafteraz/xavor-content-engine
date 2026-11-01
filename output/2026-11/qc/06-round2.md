# Editor's Memo — Post 6 (explainer reel)

## Overall verdict: PASS

A clean, specific piece that does one job and does it well. The idle-GPU finding gets its own frame, the conflict guardrail is honored, and the evidence maps correctly. A few checks I hunted hard on — the API-key line could have slid into a reframe, and the closer flirts with rule-of-three — but both stay on the right side.

## Per-check results

**V — Vocabulary: PASS.** Scanned for banned terms. No "leverage," "optimize," "seamless," "robust," "data-driven," "mission-critical." "Infrastructure" appears literally, not as the banned figurative "ecosystem/landscape." Clean.

**S — Structures: PASS.** The one I watched:
- Frame 3: "A key doesn't own a budget. A business unit does." This is contrast correcting a specific fact about who holds the budget, not an insight-faking reframe. Allowed under §6.1 (corrects specific scope). It lands.
- Frame 4: "You can't cut what you can't trace, and you can't trace what nothing meters." This is a chained causal statement, not a rule-of-three closer or triple burst. Passes.
- Frame 6: "a name, an owner, and a reason to exist or go" — a three-item list, but it's a genuine enumeration of what attribution produces, not a punchy "faster, cheaper, smarter" rhythmic closer. Borderline but within §6.4 (use three items if that's what's true).
- Frame 5: "The meters exist. The wiring doesn't." Checked for setup-and-negate. It's a plain factual contrast (controls shipped, configuration missing) that ladders directly to the big idea. Not a disguised reframe.

**M — Metaphor: PASS.** No analogies, no banned setups. "Wiring" and "meters" are literal FinOps/infrastructure terms here, not figurative metaphor verbs. "Idle GPU has a name" is personification-lite but reads as plain attribution language, not an analogy.

**F — Formatting: PASS.** No emojis, hashtags, exclamation marks, em dashes. The bold is on frame labels and the angle line (structural markup, not body copy emphasis). Every frame is under 25 words — longest is Frame 4 at 23. Seven frames fits the 6–8 explainer spec.

**E — Evidence: PASS.** Checked each claim against the ledger:
- 23,000 clusters, ~5% utilization, 95% idle → [E26], exact. Conflict guardrail with [E27] honored — the 15-30% figure is not merged in. Correct.
- API key not business unit → [E50], exact.
- "Over half... understanding the full scope of their AI spend" → [E50] at 53.4%, honestly rounded to "over half." Correct denominator (FinOps teams).
- Frame 4 unattributed infrastructure → [E29] used as concept, not as a quoted percentage. Legitimate.
No invented figures, no composite claims.

**O — One thing: PASS.** The post argues: idle GPU spend stays invisible because no one configured spend to trace to the workload. One thesis, no "and." Matches the slot angle exactly and ladders to the Configuration Gap big idea (the controls/meters exist; the configuration doesn't).

**L1 — Interchangeability: PASS.** You cannot swap GPU/FinOps for another domain. "The bill arrives sorted by API key. A key doesn't own a budget. A business unit does" is specific to how AI cloud invoicing actually works. Not generic.

**L2 — CTO respect: PASS.** A VP of Data would recognize the API-key invoice problem instantly. No wince.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment is Frame 3: the idle problem is invisible not because the number is hidden but because the invoice is structured by API key, which owns no budget, so the person accountable for the budget never sees it. That reframes idle GPU from a utilization problem into an attribution problem. Delivers.

**R — Rhythm/human: PASS.** Varied frame lengths, real cadence when read aloud. The CTA is the slot's required register and grows from Frame 6 rather than bolting on. Not metronomic.

## One improvable weakness

Frame 6 "a reason to exist or go" is the softest line — slightly cute against the precision of the rest. If revised, "a reason to keep running" would sit cleaner. Not a failure; a polish note only.

```json
{"verdict": "PASS",
 "checks": {"V": "PASS", "S": "PASS", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": ""}
```
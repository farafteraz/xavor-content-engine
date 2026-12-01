# Editor's Memo — Post 5 (carousel)

**Overall verdict: FAIL** — one mechanical structure violation (S) and a rhythm problem. The evidence is clean, the one-thing is clean, and the core idea is strong, which is why this is a fixable fail, not a teardown.

## Per-check results

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "Maturity," "governance," "exposure," "audit" are all legitimate domain language.

**S — Structures: FAIL.** Multiple contrastive-negation / reframe constructions, which is the exact pattern §6.1 bans across sentence boundaries.

- Caption: "Most companies think they could pass an AI audit. Far fewer have the governance to survive one." — classic cross-sentence "most people think X… actually Y" reframe. The pivot is a belief-vs-reality setup, not a factual correction.
- Slide 2: "Passing an audit is a feeling. Maturity is a measurement." — this is "It's not X, it's Y" in disguise (§6.1), reinforced by "grading themselves on the first and will be tested on the second," which is a second reframe stacked on it.
- Slide 5: "Confidence has outrun the controls, and the controls are what hold up under scrutiny." — borderline, but it rides the same belief-outruns-reality frame.

The contrast here is NOT the permitted kind. §6.1 allows contrast only to correct a specific fact, number, date, name, or scope. "A feeling vs a measurement" is rhetorical reframing, not a factual correction. FAIL stands.

**M — Metaphor: PASS.** No analogies, no banned setups or verbs. "Where the risk lives" is mild idiom, within tolerance.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics/caps in body, no em dashes. Slide word counts all under 25 (longest, slide 3, is 26 words — recount: "The Schellman 2026 survey of 525 US companies found the gap. 57% have a formal AI governance policy. Only 44% have documented incident response for AI." = 27 words). **Slide 3 exceeds 25 words.** Noting this under F as a soft flag; trim required regardless.

Correction: slide 3 at 27 words is a hard F violation per §9 (≤25 words/slide). **F — FAIL** as well. Fix is trivial but required.

**E — Evidence: PASS.** Every figure traces cleanly.
- 74% / 27% → E10 (525 respondents, correctly stated; the 527→525 note is handled right).
- 57% formal policy / 44% documented incident response → E11, same respondent base as E10. Correctly attributed.
- 57% data reliability top barrier → E18. Correct.
No composite claims, no CONFLICT figures stated as single numbers, denominators intact. Clean.

**O — One thing: PASS.** The post argues: the gap between believed audit-readiness and actual governance maturity is the enterprise's exposure. One idea, matches the slot angle, ladders to "the interval."

**L1 — Interchangeability: PASS.** The 74-vs-27 contrast and the Schellman specifics are not swappable for another vendor or service. Anchored.

**L2 — CTO respect: PASS.** A CTO would not wince. The "security review reads your access logs, not your self-assessment" line (slide 4) is the kind of concrete that earns respect.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment is slide 4: the realization that the thing being graded is the artifact (logs, approvals, audit trail), not the self-assessment the CTO has been mentally scoring themselves on. That reframes self-confidence as the wrong instrument. Delivered in one sentence.

**R — Rhythm/human: FAIL.** The draft leans on the two-beat reframe cadence repeatedly ("X is a feeling. Y is a measurement." / "Most companies… Far fewer…"), and that produces a metronome of paired short declaratives across slides 2, 4, and 5. It reads as an AI performing punchiness, not a human compressing prose. Once the S violations are rewritten out, the rhythm problem largely resolves, but it needs attention on its own.

## Edit notes

Fix the reframes and the rhythm together:

1. **Caption** — cut the "Most companies think… Far fewer have…" structure. Rewrite as a direct statement of fact: lead with the numbers and the consequence. Example direction: "74% of organizations believe they could pass an AI audit. 27% call their governance fully mature. A security review grades the second number, not the first." State the claim; don't stage a belief-vs-reality pivot.

2. **Slide 2** — delete "Passing an audit is a feeling. Maturity is a measurement." entirely; it is an "it's not X, it's Y" reframe. Replace with a direct claim about what self-assessment misses. Direction: name what a maturity measurement actually inspects (documented policy, incident response, access controls) versus what a confident self-rating rests on (nothing recorded). Make it one flowing thought, not two paired fragments.

3. **Slide 3** — trim to ≤25 words. Drop "found the gap" (redundant with slide 1) and tighten: "The Schellman 2026 survey of 525 US companies: 57% have a formal AI governance policy. Only 44% have documented AI incident response." (21 words.)

4. **Slide 5** — rewrite "Confidence has outrun the controls, and the controls are what hold up under scrutiny." The belief-outruns-reality frame has to go. State it straight: tie the 57% data-reliability barrier directly to audit exposure. Direction: "57% of data leaders still name data reliability as their top barrier to production. The controls an audit inspects are the same ones that barrier blocks."

5. **Rhythm pass** — after rewriting, read all six slides aloud in sequence. Break the paired-short-sentence pattern in at least two slides by letting one carry a single longer sentence. The goal is varied cadence, not six slides of the same two-beat rhythm.

Preserve slide 4 as written — it carries the L3 insight and does not reframe.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "FAIL", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "FAIL"},
 "verify_flags": [],
 "edit_notes": "Remove all contrastive-negation reframes (§6.1): Caption 'Most companies think they could pass… Far fewer have the governance to survive one' is a cross-sentence belief-vs-reality pivot — rewrite as a direct factual statement leading with the numbers and the consequence (e.g. '74% believe they could pass an AI audit. 27% call governance fully mature. A security review grades the second number, not the first.'). Slide 2 'Passing an audit is a feeling. Maturity is a measurement.' is 'it's not X, it's Y' in disguise — delete and replace with a direct claim naming what a maturity measurement inspects (documented policy, incident response, access controls) versus what a confident self-rating rests on; make it one flowing thought, not paired fragments. Slide 5 'Confidence has outrun the controls, and the controls are what hold up under scrutiny' rides the same belief-outruns-reality frame — restate straight by tying the 57% data-reliability barrier directly to audit exposure. F violation: Slide 3 is 27 words, over the 25-word cap — trim to e.g. 'The Schellman 2026 survey of 525 US companies: 57% have a formal AI governance policy. Only 44% have documented AI incident response.' (21 words). R: after rewriting, break the paired-short-sentence metronome across slides 2, 4, 5 by letting at least two slides carry one longer varied sentence. Preserve slide 4 unchanged — it delivers the L3 insight (the audit grades artifacts, not the self-assessment) and does not reframe. Evidence, one-thing, and depth are all clean; this is a structure-and-rhythm rewrite only."}
```
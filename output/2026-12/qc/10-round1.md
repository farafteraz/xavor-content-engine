# Editor's Memo — Post 10 (explainer reel)

**Overall verdict: FAIL.**

The reel is mostly clean and the number pairing lands. But Frame 6 closes on a banned contrastive-negation structure, and it recurs in the caption. That's a mechanical FAIL on S. Everything else holds.

## Per-check results

**V — Vocabulary: PASS.** No banned words. "Foundation" in Frame 6 is used literally (data foundation), not as a banned metaphor verb, and it isn't on the §5 list.

**S — Structures: FAIL.**
- Frame 6: "The agent was never the hard part. The foundation under it is." This is a cross-sentence contrastive negation — the "not X, but Y" reframe (§6.1), exactly the sneaky form the spec flags ("applies ACROSS sentence boundaries"). It negates one thing to elevate another without stating a specific. FAIL.
- Caption, reinforcing: "Agents scaled faster than data got ready this year. The distance between those two numbers is where pilots stall." The first sentence is a soft setup, borderline, but it carries a real fact (the two curves moved at different rates), so it survives on its own. The hard hit is Frame 6.

**M — Metaphor: PASS.** Frame 4 ("An agent does not read a slide deck about your data. It reads the data.") is literal and sharp. No analogy setups, families, or metaphor verbs. "Foundation under it" in Frame 6 edges toward the banned "foundation of" family but reads literally here — the fix for S will likely retire it anyway.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics/caps in body copy, no em dashes. Seven frames is within the 6–8 spec for an explainer reel. Every frame is one line, well under any word cap.

**E — Evidence: PASS.** Three claims, all traced correctly:
- Frame 1: 40%, up from 27% → [E22]. Exact.
- Frame 2: 7% completely ready → [E19]. Exact.
- Frame 3: 77% average/poor/very poor → [E20]. Exact.
No composite claims, no CONFLICT figures stated as single numbers, denominators intact. Frames 4–6 are interpretation, not new facts.

**O — One thing: PASS.** The post argues: companies scaled agents faster than they made data ready, and that gap is where pilots stall. One idea, matches the slot angle, ladders to "the interval" (the readiness control arrives after the capability).

**L1 — Interchangeability: PASS.** The number pairing is specific to agents and data readiness; swap "agent" for another technology and Frame 4 ("It reads the data. Whatever is wrong, it inherits.") breaks. Grounded.

**L2 — CTO respect: PASS.** Frame 4 is the kind of plain mechanical truth a technical exec respects. No content-marketing wince.

**L3 — Cognitive depth: PASS.** The moment is Frame 4: "An agent does not read a slide deck about your data. It reads the data. Whatever is wrong, it inherits." That reframes data readiness from a reporting problem to an execution surface — the "I hadn't considered that" beat for a VP of Data who has been treating readiness as a dashboard metric.

**R — Rhythm/human: PASS, with one note.** Lengths vary, the frames read like speech, the CTA is the mandated register and lands naturally. Only soft spot is the caption's second/third sentence rhythm ("that distance is yours to close" after "where pilots stall") leans slightly tidy, but it's within anti-overfitting tolerance.

## Edit notes

One fix required, in Frame 6 (and tighten the caption while you're there).

1. **Frame 6** — kill the contrastive negation "The agent was never the hard part. The foundation under it is." Replace with a direct positive claim that carries a specific or restates the stall mechanism without the X/Y pivot. Options that work:
   - "You can scale the agent in a week. Getting the data ready is the year of work underneath it." (states the asymmetry as fact, no negation)
   - Or close on consequence: "Scale the agent on data you rated poor, and the pilot that stalls is the one you already shipped." (ties Frame 3's 77% to the stall)
   Pick one; keep it literal, no "foundation of" metaphor.

2. **Caption** — the current open is fine, but if you want to de-risk the soft setup, lead with the fact plainly: "40% of large companies scaled agents this year. 7% say their data is ready for them. That distance is where pilots stall, and if you lead data, it's yours to close." That removes any S ambiguity and keeps the voice.

Nothing else changes. Re-run S after the Frame 6 rewrite.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Frame 6 is a cross-sentence contrastive negation (§6.1): 'The agent was never the hard part. The foundation under it is.' Replace with a direct positive claim, no X/Y pivot and no 'foundation of' metaphor. Use either 'You can scale the agent in a week. Getting the data ready is the year of work underneath it.' or tie to Frame 3: 'Scale the agent on data you rated poor, and the pilot that stalls is the one you already shipped.' Optionally tighten the caption to lead with the plain facts: '40% of large companies scaled agents this year. 7% say their data is ready for them. That distance is where pilots stall, and if you lead data, it's yours to close.' Re-run check S after the Frame 6 rewrite; all other checks pass."}
```
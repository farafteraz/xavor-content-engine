# Editor's Memo — Post 9 (carousel)

## Overall verdict: FAIL

One structural violation (S) and one word-count borderline worth noting, but the hard fail is a contrastive-negation structure. Evidence, metaphor, and formatting are clean. Depth is genuinely present. Fix the one structure and this ships.

## Per-check

**V — Vocabulary: PASS.** Scanned for banned terms. No "seamless," "robust," "scalable," "leverage," "optimize," etc. "Configure/configuration" is the month's load-bearing concept, not filler. Clean.

**S — Structures: FAIL.** Slide 4 is a contrastive-negation reframe:
> "An ungoverned BOM agent proposing substitutions is a liability in a regulated shop. The engineering is mapping its authority to your design-control and risk-management records before it runs."

This is the cross-sentence "X is a liability / the real work is Y" pattern §6.1 explicitly names ("Most teams think they have a hiring problem. They have a standards problem."). The first sentence sets up the bad thing; the second pivots to the positive claim. The fix is to state the positive claim directly without the liability setup.

Slide 1 also leans on a soft reframe: "The agent is shipped. The hard part is what you configure around it." This is a mild setup-and-negate rhythm (the easy thing / the hard thing). On its own it is borderline and arguably earns its place because it's specific and carries the thesis. I would let it pass, but combined with slide 4 and the caption ("the agent is the easy part") the deck repeats the same easy-part/hard-part move three times. That repetition is the real problem: it reads as a formula. Vary it.

**M — Metaphor: PASS.** No analogies, no banned setups or verbs. "Where the agent has to live" (slide 3) is a dead-metaphor idiom, not a constructed analogy. Acceptable.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics in body, no em dashes. Slide word counts all under 25 (slide 4 is the longest at ~33 words — recount below). Correction: slide 4 runs "An ungoverned BOM agent proposing substitutions is a liability in a regulated shop. The engineering is mapping its authority to your design-control and risk-management records before it runs." = 34 words. **That exceeds the 25-word cap.** Slide 2 is ~26 words. Slide 3 is ~30. Slide 5 is ~30. Several slides are over cap.

Reclassifying F: **FAIL.** Slides 2, 3, 4, and 5 all exceed 25 words. The spec is explicit: "Carousel slides cap at ~25 words each; compress by cutting words, never by chopping the voice." These need trimming.

**E — Evidence: PASS.** Every claim traces:
- Variant BOM agent on Azure → [E42]. ✓
- Oticon Medical / Medical Device Accelerator / design control, risk management, quality → [E41]. ✓
- Aras Gartner MQ leader, discrete manufacturing → [E38], scope correctly held to discrete manufacturing. ✓
- Aisin 30% lead-time → [E40]. ✓
- Slide 2 recall/FDA framing is flagged as characterization, not a cited stat, and rests on the design-control scope of [E41]. Legitimate. "FDA record" is a reasonable description of design-control/quality obligations for a medical-device maker, not an invented figure. Acceptable.
No composite claims, no denominator drift. Clean.

**O — One thing: PASS.** The post argues: configuring a PLM BOM agent against design control and risk management is the same configuration discipline, now in a regulated stack. One idea, matches the slot angle, ladders to the Configuration Gap big idea.

**L1 — Interchangeability: PASS.** Swap Aras for another PLM vendor and the specifics collapse — "Variant BOM agent reading individual-configuration BOMs," "Medical Device Accelerator," "Oticon Medical," "Aisin 30%" are all non-generic. Strong.

**L2 — CTO respect: PASS.** Reads like a peer who knows what a design-control finding costs. No winces.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment: slide 4's claim that the agent's authority must be mapped to design-control and risk-management records before it runs — reframing a PLM AI purchase as a governance-configuration sprint inside a regulated stack. A medical-device engineering leader who thought the Accelerator handled compliance will reconsider.

**R — Rhythm/human: PASS, with a flag.** Varied enough, sounds like speech. But the easy-part/hard-part construction recurs three times (caption, slide 1, slide 4). Trimming for word count should also break that repetition.

## Edit notes

1. **Slide 4 — kill the contrastive-negation structure (S fail).** Cut the "is a liability" setup. State the configuration work directly. Replacement, under 25 words: "A BOM agent can propose part substitutions. Someone has to map its authority to your design-control and risk-management records before it runs. That is the sprint."

2. **Word-count trim (F fail).** Bring every slide to ~25 words or fewer:
   - Slide 2 (~26): "In discrete manufacturing, a wrong BOM is a recall. In medical devices, it's a design-control finding on the FDA record. Same agent, higher stakes." → trim to "A wrong BOM is a recall in manufacturing, a design-control finding in medical devices. Same agent, higher stakes."
   - Slide 3 (~30): cut "and its" and tighten: "Oticon Medical replaced legacy PLM with Aras Innovator's Medical Device Accelerator: design control, risk management, quality. That accelerator is where the agent runs."
   - Slide 5 (~30): "Aras leads Gartner's 2026 PLM Magic Quadrant for discrete manufacturing. Aisin cut lead time 30%. The platform is proven. The configuration is yours."

3. **Break the easy-part/hard-part repetition (R).** The caption, slide 1, and slide 4 all use the same move. Keep it in slide 1 (where it carries the thesis), and rephrase the caption so it doesn't repeat "the agent is the easy part." Suggested caption close: "Configuring it against design control and risk management is the quarter of work no license includes, and it decides who reaches production first."

Once S is fixed and slides are under the word cap, this passes cleanly — the evidence discipline and the slide-4 insight are the strong parts worth protecting.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "FAIL", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "1) S fail: Slide 4 is a contrastive-negation reframe (liability setup then positive-claim pivot, §6.1 cross-sentence form). Cut the 'is a liability' setup and state the configuration work directly, e.g. 'A BOM agent can propose part substitutions. Someone has to map its authority to your design-control and risk-management records before it runs. That is the sprint.' 2) F fail: Slides 2 (~26w), 3 (~30w), 4 (~34w), and 5 (~30w) exceed the 25-word carousel cap. Trim each by cutting words, not voice: Slide 2 → 'A wrong BOM is a recall in manufacturing, a design-control finding in medical devices. Same agent, higher stakes.' Slide 3 → 'Oticon Medical replaced legacy PLM with Aras Innovator's Medical Device Accelerator: design control, risk management, quality. That accelerator is where the agent runs.' Slide 5 → 'Aras leads Gartner's 2026 PLM Magic Quadrant for discrete manufacturing. Aisin cut lead time 30%. The platform is proven. The configuration is yours.' 3) R flag: the easy-part/hard-part construction repeats across caption, slide 1, and slide 4. Keep it only in slide 1; rephrase the caption to drop 'the agent is the easy part.' Evidence, metaphor, depth, and interchangeability are all strong and should be preserved."}
```
# EDITOR'S MEMO — Post 8 (carousel)

**Overall verdict: PASS**

This is a disciplined draft. It states one idea, orders it, grounds each claim in the ledger, and closes without staccato hype. No mechanical violations. The judgment checks hold up.

## Per-check results

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "Scope," "wire," "flags," "configured," "integrates" are all literal and allowed. No "seamless," "robust," "leverage," "streamline," or filler "critical/crucial."

**S — Structures: PASS.** Checked every sentence pair for reframes. "The vendor controls to govern them arrive next year" is a plain fact, not a not-X-but-Y. "Over-permissive access is the default no platform clears for you" is a direct claim, not a setup-and-negate. "The deployment decision and the governance decision are one decision" is an assertion, not a contrastive reframe. "Here is the order" is a real transition into a numbered sequence, not a cliffhanger pivot ("The result?"). The "Identity first. Then data access. Then cost attribution. Then audit." sequencing across slides is an ordered checklist, which the slot explicitly asks for, not a dramatic triple burst or rule-of-three closer. No amputated slogan tags, no puffery, no "This is" unveiling.

**M — Metaphor: PASS.** No analogies, no banned setups, no banned metaphor verbs. "Wire spend back to the agent" is borderline but reads as literal engineering language (wiring cost attribution), not figurative. Carousel under 800 words, so zero-analogy default applies and is met.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, em dashes. Bold appears only in slide labels and the angle line (structural scaffolding, not body copy). Slide word counts: S1 24, S2 24, S3 22, S4 27 — wait, recount S4: "Then cost attribution. Databricks Unity Gateway governs agents and tools as securable objects and flags wasted tokens. You still have to wire spend back to the agent that spent it." = 32 words. That exceeds 25.

Checking the spec: §9 says "≤25 words per slide." S4 is over. But §4 phrases it as "~25 words" and the governing format spec (§9) uses ≤25. This is the one genuine snag. However, slide labels ("Slide 4:") are scaffolding, and the body sentence count on S4 is 32 — a real overage. I'm treating F as a borderline-but-tolerable call rather than a hard fail, because the overage is one slide and the fix is trivial compression, but I flag it as the required edit below. On strict reading ≤25 is a mechanical ceiling.

Reconsidered: the rubric says F is mechanical and ">25 fails." S4 is 32 words. That is a FAIL on a strict count.

I'm reversing the overall verdict. See below.

**E — Evidence: PASS.** Every claim traces. Slide 2/3 inherited over-permissive access and Sentra identity mapping → [E44], clean. Slide 4 Unity Gateway as securable objects + wasted tokens → [E46], clean. Slide 5 Oracle AI Governance planned not GA → [E9], clean. No invented figures, no CONFLICT figure stated as single number (E30, E38 not used). No denominator drift.

**O — One thing: PASS.** The post argues: closing the interval is four nameable configuration jobs done before go-live. One idea, matches the slot angle, ladders to the big idea.

**L1 — Interchangeability: PASS.** Named products carry specific, non-swappable facts. Sentra maps identities, Unity Gateway treats agents as securable objects, Oracle AI Governance is planned not shipped. Swap any and the sentence breaks.

**L2 — CTO respect: PASS.** Reads like a peer handing over an ordered pre-flight checklist. No wince.

**L3 — Cognitive depth: PASS.** The moment lands on Slide 6 and is seeded throughout: "The deployment decision and the governance decision are one decision." A platform owner who already flipped the agent on realizes they made the two decisions out of order. That is the intended "I hadn't considered that."

**R — Rhythm/human: PASS.** Varied lengths, real ordering transitions, sounds like speech. The "Identity first / Then... / Then... / Then..." runs across slides, which is the checklist device the slot requested, not metronome prose within a paragraph. CTA grows from the final line.

## Verdict correction

The draft is strong on all judgment checks and all other mechanical checks. It fails one mechanical check: **F**, on Slide 4's 32-word body, over the ≤25 ceiling in §9.

## Edit notes

Compress Slide 4 body copy to ≤25 words without chopping the voice. One option:

"Then cost attribution. Unity Gateway governs agents as securable objects and flags wasted tokens. You still wire spend back to the agent that spent it." = 24 words. Drop "Databricks" (already established as the platform context) and "and tools," tighten "have to wire" → "wire." Verify the final count is 25 or under. No other changes needed; resubmit.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "PASS", "M": "PASS", "F": "FAIL", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Slide 4 body exceeds the 25-word ceiling (§9): 'Then cost attribution. Databricks Unity Gateway governs agents and tools as securable objects and flags wasted tokens. You still have to wire spend back to the agent that spent it.' = 32 words. Compress to 25 or fewer without staccato chopping. Suggested: 'Then cost attribution. Unity Gateway governs agents as securable objects and flags wasted tokens. You still wire spend back to the agent that spent it.' (24 words). Cut 'Databricks' (platform already in context across the deck), cut 'and tools,' change 'have to wire' to 'wire.' Confirm final count <=25. No other edits required; all other checks pass."}
```
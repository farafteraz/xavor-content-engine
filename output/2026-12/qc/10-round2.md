# Editor's Memo — Post 10 (explainer reel)

**Overall verdict: PASS**

This one earns it. The number pairing is honest, the data traces cleanly, and the depth moment lands without a trick. A few notes below, none fatal.

## Per-check results

**V — Vocabulary: PASS.** Scanned for banned terms. "Scale" appears repeatedly but as a literal verb tied to a specific statistic ("scale AI agents at scale in a function"), not the banned adjective "scalable." No "optimize," "seamless," "robust," "leverage," none of the filler set. Clean.

**S — Structures: PASS.** The dangerous line is Frame 4: "An agent does not read a slide deck about your data. It reads the data." This reads as a potential contrastive negation, but it survives the spec's carve-out: it corrects a specific, concrete fact about what an agent actually consumes, and the positive claim ("it reads the data. Whatever is wrong, it inherits.") is the load-bearing half. It's not "not X, it's Y" posturing; it's a factual correction of a mental model. Frame 5's "between what you scaled and what you can trust" is an appositive, not a reframe. No triple bursts, no rule-of-three closer, no "This is" unveiling, no cliffhanger pivot, no slogan tags.

**M — Metaphor: PASS.** "Where pilots stall" and "the gap pilots fall into" are literal process language, not journey/map metaphor. No banned setups or metaphor verbs. The reel runs well under 800 words so the analogy budget is zero anyway, and nothing trips it.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics in body, caps, or em dashes. Checked every frame for word count: longest is Frame 1 at ~17 words, Frame 6 at ~20. All under 25. Caption is 3 sentences. Design note is support text, not body copy.

**E — Evidence: PASS.** Three claims, three clean traces:
- Frame 1: "40%... up from 27%" → [E22], exact.
- Frame 2: "7% say... completely ready" → [E19], exact, correct population (HBR/Cloudera, enterprise IT leaders).
- Frame 3: "77% rate their data average, poor, or very poor" → [E20] (AIIM), exact.
No merged composites, no CONFLICT figures stated as single numbers, no base-population drift. Frames 4–6 are argument, not new claims. Good discipline.

**O — One thing: PASS.** The post argues: companies are scaling agents faster than their data is ready for them, and that gap is where pilots die. One idea, no "and" needed. Matches the slot angle exactly and ladders to "the interval" (the readiness gap is one face of the control gap).

**L1 — Interchangeability: PASS.** Swap "AI agents" for "RPA" or "analytics dashboards" and Frame 4 breaks ("an agent reads the data... inherits whatever is wrong") — that mechanism is specific to autonomous agents consuming live data, not to any generic tool. The numbers are agent-specific too.

**L2 — CTO respect: PASS.** No wince. The data-leader framing is sharp and the ownership line ("it's yours to close") is a peer statement, not a sales nudge.

**L3 — Cognitive depth: PASS.** The moment is Frame 6: "the pilot that stalls is the one you already shipped." It reframes a stalled pilot as a production liability already in the wild, not a lab experiment to abandon quietly. A VP of Data who assumed "pilot fails, no harm done" gets the jolt. Frame 4 supports it by explaining why data quality is non-negotiable for agents specifically.

**R — Rhythm/human: PASS.** Varied frame lengths, real spoken cadence ("Ask those same teams if their data is ready"). The CTA lands naturally after Frame 6's sting. Not metronome, not staccato-hype.

## One improvable weakness (non-blocking)

Frame 5 and Frame 6 both carry the word "stall," and Frame 5's "that distance, between what you scaled and what you can trust" slightly echoes the caption's "that distance." Consider tightening Frame 5 to avoid the double-"distance" / double-"stall" so the two closing frames don't tread the same ground. Optional polish, not a fail.

```json
{"verdict": "PASS",
 "checks": {"V": "PASS", "S": "PASS", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": ""}
```
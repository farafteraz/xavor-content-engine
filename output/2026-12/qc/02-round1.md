# Editor's Memo — Post 2 (explainer reel)

## Overall verdict: FAIL

The copy is tight, specific, and well-sequenced. It lands the big idea cleanly and respects the slot. But it trips two mechanical structure checks, and one of them is squarely in the banned list.

---

## Per-check results

**V — Vocabulary: PASS.**
Scanned word by word. No banned vocabulary. "Volume is not the risk" uses "risk" literally, not as filler.

**S — Structures: FAIL.**
Two hits.

1. Frame 3 — cliffhanger pivot (§6.5): "Here is the problem with that order." This is the "But here's the thing:" family. It announces a problem instead of stating it. Write the next sentence directly.
2. Frame 5 — contrastive negation / reframe (§6.1): "Volume is not the risk. The missing trail is." This is the "Not X. Y." pattern across two sentences. The spec allows contrast only to correct a specific fact, number, date, name, or scope. "Volume" vs "missing trail" is a conceptual reframe, not a factual correction, so it fails.

Borderline but acceptable: Frame 7's "Most teams made them out of order" restates the big-idea proof line and reads as a direct claim, not a setup-and-negate. It stays.

**M — Metaphor: PASS.**
No analogies, no banned setups, no metaphor verbs. "Swept up after it" is literal enough to pass.

**F — Formatting: PASS.**
No emojis, hashtags, exclamations, bold/italics/caps in body, no em dashes. Frames are single lines, well under any cap. Bold appears only in the scaffolding labels ("Angle:", "Caption"), not body copy.

**E — Evidence: PASS.**
Two factual claims, both sourced.
- Frame 1 / caption — Hunter GA November, goal across sessions, own memory → [E3]. Clean.
- Frame 5 — Databricks agent queries outrun human queries in its own environments → [E47]. Clean. Note the draft cites [E47] correctly rather than [E46] from the slot's evidence list; [E47] is the right entry for this claim, so no drift.
No invented numbers, no CONFLICT figures stated as single values.

**O — One thing: PASS.**
The post argues: configure the control layer before the agent goes live, because you cannot audit retroactively what an agent already did. One idea, matches the slot angle, ladders to "The interval."

**L1 — Interchangeability: PASS.**
The Hunter-specific detail (weeks-long goal pursuit, memory across sessions) and the Databricks query-volume fact are not swappable. Replace Hunter with a stateless agent and Frame 1 breaks, which is what you want.

**L2 — CTO respect: PASS.**
The order-of-operations framing is a real engineering point, not content marketing. A VP of Engineering would not wince.

**L3 — Cognitive depth: PASS.**
The "I hadn't considered that" moment is Frame 3/4: the audit built after go-live has no record of the first three weeks because the agent ran autonomously the whole time. That reframes the governance decision as a sequencing decision, not a tooling decision. Delivered.

**R — Rhythm/human: PASS, with one weakness.**
Sentence lengths vary, transitions are real, it reads like speech. The one weakness is that Frame 5's reframe ("Volume is not the risk. The missing trail is.") is the most machine-flavored beat in the reel — which is the same thing the S check flags. Fixing S fixes R's only soft spot.

---

## Edit notes

Two surgical fixes, no structural rewrite needed.

1. **Frame 3** — delete the cliffhanger announcement. Replace "Here is the problem with that order. An agent runs for three weeks before the audit exists to watch it." with a direct statement, e.g.: "That order leaves the agent running for three weeks before the audit exists to watch it." Lead with the fact, drop the "Here is the problem" scaffolding.

2. **Frame 5** — kill the "Not X. Y." reframe. Keep the Databricks fact, state the consequence plainly. Replace "Databricks already sees agent queries outrun human queries inside its own environments. Volume is not the risk. The missing trail is." with something like: "Databricks already sees agent queries outrun human queries inside its own environments. Every one of those runs with no trail is a record you cannot get back." State the point about the missing trail directly instead of correcting a strawman ("volume").

Both edits preserve the evidence, the voice, and the one idea. After them, re-run S only.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Frame 3: delete the cliffhanger pivot 'Here is the problem with that order.' Lead with the fact instead, e.g. 'That order leaves the agent running for three weeks before the audit exists to watch it.' Frame 5: remove the contrastive-negation reframe 'Volume is not the risk. The missing trail is.' Keep the Databricks [E47] fact and state the consequence directly, e.g. 'Databricks already sees agent queries outrun human queries inside its own environments. Every one of those runs with no trail is a record you cannot get back.' Preserve all evidence, voice, and the single idea; re-run the S check after."}
```
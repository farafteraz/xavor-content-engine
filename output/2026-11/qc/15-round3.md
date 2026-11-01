# Editor's Memo — Post 15 (carousel)

**Overall verdict: FAIL.** One mechanical structure violation on Slide 3, and a rhythm/fragment issue on Slide 5 that compounds it. Evidence is clean and well-handled, which is the hard part — but the structures check is a HARD check and it fails.

## Per-check results

**V — Vocabulary: PASS.** Scanned for banned terms. "Configuration," "governance," "cost center," "sprint," "platform" are all legitimate. No hits. Note: "ladders to" language lives only in the brief, not the copy.

**S — Structures: FAIL.**
- Slide 3: "The trait the strong-ROI enterprises share is organizational." This is a soft reveal-setup, but the harder problem is the embedded contrastive frame carried by the brief and surfacing in the copy: Slide 4's "They configured first, then named who owns it" and Slide 3's "is organizational" together operate as a *not-the-model-but-the-org* reframe. The spec bans contrastive negation across sentence boundaries, including the "Most teams think X; actually Y" shape. Slide 3 is the "actually it's organizational" pivot. The positive claim ("enterprises with one approved platform and a named owner report far higher ROI") should be stated flat without the "the trait they share is X" framing, which is a mild unveiling device.
- Slide 5: "Accountability without control is the trap." — amputated slogan / puffery-adjacent framing used as a hook. State the condition plainly.
- Slide 5: "Map agent permissions. Attribute spend to a cost center. Name an owner." — this is a dramatic triple burst (§6.3), three punchy imperative fragments in sequence. The spec explicitly bans the staccato fragment chain even when the items are real.

**M — Metaphor: PASS.** "Trap" on Slide 5 is a dead metaphor bordering on figurative, but it is not from a banned family and reads as plain English. No analogy setups, no banned verbs. Clears.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, em dashes, caps in body. Slide word counts all under 25 (highest is Slide 5 at ~24). Bold appears only in slide labels and the angle line, which are scaffolding, not body copy.

**E — Evidence: PASS, and handled well.** Every number traces:
- Slide 1/5 two-thirds → [E48]. Correct.
- Slide 2 "over 40% canceled by 2027... governance, ROI, cost" → [E16]. Correct, including the "not technical limits" framing.
- Slide 4 "50% vs 9%" and "58% vs 24%" → [E18]. These are conditional strong-ROI rates, and the draft correctly states them as such rather than as the composition of a single cohort. The evidence note flagging this explicitly is exactly the discipline this check wants. No CONFLICT figures used. No [verify] items needed.

**O — One thing: PASS.** The post argues: CTOs are accountable for agent systems they do not control, and the fix is configuring controls they already own, scopable this quarter. One idea, matches the slot, ladders to the Configuration Gap.

**L1 — Interchangeability: PASS, narrowly.** The copy is not swappable because it is anchored to named survey splits (approved platform, designated owner) and the specific accountability stat. Swap "agent stack" for another technology and Slides 3–4 break, which is what we want.

**L2 — CTO respect: PASS.** The numbers do the work and the ask is concrete (scope a sprint this quarter). A CTO would not wince. The one risk is Slide 5 reading as a checklist, addressed under R/S.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment lands on Slide 4: the differentiator is organizational (one platform, one owner), not better models, with hard splits attached. That reframes the reader's instinct to buy their way out.

**R — Rhythm/human: FAIL.** Slide 5 is a fragment chain ("Map agent permissions. Attribute spend to a cost center. Name an owner.") that reads as the metronome staccato the spec warns against. Combined with "Accountability without control is the trap" as a bolted-on opener, Slide 5 is the weakest beat and sounds machine-assembled rather than spoken.

## Edit notes

Two slides need rework; leave Slides 1, 2, 4, 6 and all evidence handling as is.

**Slide 3** — remove the unveiling frame. Replace "The trait the strong-ROI enterprises share is organizational. They consolidated onto one approved platform and named someone to own it." with a flat positive statement, e.g.: "The enterprises reaching strong ROI did the same two things: consolidated onto one approved platform and named a person to own it." Do not carry the "it's not the model, it's the org" implication across into Slide 4.

**Slide 4** — delete the trailing "They configured first, then named who owns it," which functions as the back half of the cross-slide reframe and adds an ordering claim the evidence does not support. Keep the two splits. If a closing line is needed, state the shared fact plainly: "Both are configuration and ownership decisions, not model choices." (Single contrast correcting scope — permitted — but only if you want it; cleaner to end on the numbers.)

**Slide 5** — rewrite out of the triple burst and the slogan opener. Fold the three actions into a flowing sentence: "You own the controls already. The work is wiring them to your CMDB, attributing spend to a cost center instead of an API key, and naming an owner. Scope it as one sprint this quarter." That keeps every specific, kills the fragment chain, and lands the sprint ask in the home voice. Watch the word count: the version above runs ~38 words, so trim to fit ≤25, e.g.: "You own the controls. The work is wiring them to your CMDB, attributing spend to a cost center, and naming an owner. One sprint." (~24 words.)

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "FAIL"},
 "verify_flags": [],
 "edit_notes": "Slide 3: remove the unveiling frame 'The trait the strong-ROI enterprises share is organizational.' State flat: 'The enterprises reaching strong ROI did the same two things: consolidated onto one approved platform and named a person to own it.' Slide 4: delete 'They configured first, then named who owns it.' — it completes a cross-slide not-the-model-but-the-org reframe and adds an unsupported ordering claim; keep the two ROI splits and end on the numbers. Slide 5: eliminate the triple-burst fragment chain ('Map agent permissions. Attribute spend to a cost center. Name an owner.') and the slogan opener 'Accountability without control is the trap.' Replace with a single flowing sentence under 25 words, e.g.: 'You own the controls. The work is wiring them to your CMDB, attributing spend to a cost center, and naming an owner. One sprint.' Leave Slides 1, 2, 6, the caption, and all evidence mappings unchanged."}
```
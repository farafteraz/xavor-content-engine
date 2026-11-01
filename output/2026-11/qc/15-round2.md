# Editor's Memo — Post 15 (carousel)

**Overall verdict: FAIL** (one mechanical hit on S; the evidence and depth otherwise hold up).

## Per-check results

**V — Vocabulary: PASS.** No banned words. "Remedy," "configuration," "cost center," "sprint" are all clean. No filler-crucial/critical hits.

**S — Structures: FAIL.** Contrastive negation appears in two places.
- Slide 2: "The reasons are governance, ROI, and cost. Not the models." This is the "Not X" cross-sentence reframe. The spec allows contrast only to correct a specific fact/number/scope. "Not the models" corrects a scope but does so as a rhetorical reframe tag, and it tracks directly to the big idea's own banned phrasing ("not technical limits"). Rewrite to state the positive directly.
- Caption and Slide 1 angle: "The remedy is not another platform but configuring the controls..." — "not X but Y" contrastive negation. The slot angle itself carries this construction; the draft inherited it. Must be rewritten as a positive claim.
- Slide 5: "Accountability without control is the trap." Borderline. Not a reframe, acceptable as a direct claim. No fail here.

**M — Metaphor: PASS.** "Trap" is a dead-metaphor noun used literally enough; no setups, no banned verbs, no analogy.

**F — Formatting: FAIL on process, PASS on output.** Body copy is clean: no emojis, hashtags, exclamations, em dashes. Slide word counts all under 25 (Slide 4 is the longest at ~22). The bold on slide labels ("**Slide 1:**") and the "**Angle:**" / "**Caption**" headers are scaffolding, not body copy, so they don't count against F. No formatting violation in shippable copy. **F PASS.**

**E — Evidence: PASS.** This is the check most likely to drift here, and the draft handles the known trap correctly. E18 is a set of conditional strong-ROI rates (one approved platform 50% vs 9%; designated CAIO 58% vs 24%), and the draft states them as exactly that — conditional rates, not the composition of the 7% group. The "Evidence used" note explicitly flags this ("Stated as conditional strong-ROI rates, not as the composition of any single group"), which is the correct denominator discipline. E16 (40%, 2027, governance/ROI/cost) is quoted accurately. E48 (two-thirds accountable for systems they don't fully control) is accurate. No invented figures, no composite merges. Good.

One note: Slide 3's "The trait the strong-ROI enterprises share is organizational" generalizes E18 into a single "trait" claim. E18 supports the organizational-factor point; the big idea asserts the 7% "share one trait: an approved platform and a designated owner, not better models [E18]." This is within supportable range. PASS.

**O — One thing: PASS.** The post argues one thing: you are accountable for agent systems you don't control, and the fix is a scopable configuration sprint on controls you already own. Matches the slot. Ladders to the Configuration Gap.

**L1 — Interchangeability: PASS.** The numbers (50/9, 58/24, 40%, two-thirds) and the specific actions (map agent permissions, attribute spend to a cost center, name an owner) are not swappable for a generic technology. You can't drop in "cloud migration" and keep the sentence true.

**L2 — CTO respect: PASS.** Reads like a peer putting a board slide in front of a VP of Eng. No vendor deference, no hype.

**L3 — Cognitive depth: PASS, thin but present.** The "I hadn't considered that" moment is Slide 4's reordering: "They configured first, then named who owns it." The non-obvious claim is that the ROI gap is organizational configuration, not model quality — and that configuring precedes ownership. A CTO who assumed the fix was a better model or a new platform gets the jolt. It lands, if quietly.

**R — Rhythm/human: PASS, with one caution.** Carousel compression allows shorter beats, and the draft mostly varies well. Slide 2 is the weakest: "The reasons are governance, ROI, and cost. Not the models." reads as the staccato-fragment tell the spec warns against, and it's also the S violation. Fixing S fixes the rhythm wobble.

## Edit notes

Two targeted fixes, both on contrastive negation:

1. **Slide 2** — remove the "Not the models" tag. Rewrite as a positive scope claim. Replacement: "Gartner expects over 40% of agentic projects canceled by 2027. The causes are governance, ROI, and cost, not model quality." — wait, that keeps "not." Use instead: "Gartner expects over 40% of agentic projects canceled by 2027. Governance, ROI, and cost drive the cancellations, while the models work fine." Or tighter: "Gartner expects over 40% of agentic projects canceled by 2027. Governance, ROI, and cost are what kill them." (drop the model contrast entirely — the "it's not technical" point is already implied and reappears in the big idea). Prefer the tightest version.

2. **Caption and Slide 1 angle line** — kill "not another platform but." The caption already does this well in its second sentence ("The remedy is configuration you can scope this quarter"), so the caption is actually clean. The violation lives in the restated **Angle** header at the top of the draft, which carries "the fix is not another platform but configuring...". That header is scaffolding, not shipped copy — but since it mirrors the slot angle and could leak into production, rewrite the angle statement to the positive: "the fix is configuring the controls they already own against their CMDB, cost centers, and a named owner." Confirm the shipped slides contain no "not another platform but" construction. They currently do not, which is good.

Net: the only shipped-copy fix required is Slide 2. Make that one change and the draft passes.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Fix one shipped-copy structure violation on Slide 2. Current: 'The reasons are governance, ROI, and cost. Not the models.' — this is cross-sentence contrastive negation (Not X). Rewrite as a direct positive claim, e.g. 'Gartner expects over 40% of agentic projects canceled by 2027. Governance, ROI, and cost are what kill them.' Drop the 'Not the models' tag entirely; the technical-limits point is already implied. Also rewrite the draft's top Angle header to remove 'not another platform but' (contrastive negation) and state it positively: 'the fix is configuring the controls they already own against their CMDB, cost centers, and a named owner.' The shipped slides and caption are otherwise clean on S; the caption's second sentence already states the positive correctly. Evidence discipline on E18 is handled correctly (conditional rates, not group composition) — do not touch it."}
```
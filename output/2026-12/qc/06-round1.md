# Editor's Memo — Post 6 (explainer reel)

**Overall verdict: FAIL.**

The draft is clean on vocabulary, structure, metaphor, and formatting. It fails on evidence: Frame 4 cites a number the draft's own notes admit is wrong, and the [verify] flag is a confession, not a fix.

## Per-check

**V — PASS.** No banned vocabulary. "The fix," "least privilege," "identity-level" are all plain and specific.

**S — PASS.** I hunted for reframes. Frame 2's "Not the task's access. The person's." looks like contrastive negation, but it's correcting a specific scope claim (whose access the agent actually runs with), which §6.1 explicitly permits: contrast allowed to correct a specific fact or scope. It reads as a true mechanism, not a rhetorical pivot. "This is integration work" (Frame 6) opens with the subject legitimately, not as a §6.6 unveiling. No triple bursts, no rule-of-three closers, no cliffhangers.

**M — PASS.** No analogies, no metaphor setups. "Wired in" (Frame 6) is borderline against §7's banned verb "injected/baked in" family, but "wired in" reads as literal engineering vocabulary here (identity and classification wired into the deployment path), not a metaphor for abstract work. Acceptable.

**F — PASS.** No emojis, hashtags, exclamations, em dashes. Caption is 2 sentences. Frame word counts all well under 25. Bold appears only in the scaffolding labels (**Angle:**, **Caption**), not in body copy.

**E — FAIL.** Two problems, one fatal.

1. Frame 4 states: "57% of data leaders say governance has not kept pace with how AI is already being used." [E18] reads: "57% of data leaders cite data reliability as top barrier to production; 76% say AI governance has not kept pace with usage." The draft has welded the 57% figure onto the governance-pace claim. Those are two different statistics about two different things. 57% is the data-reliability number; the governance-pace number is 76%. This is exactly the wrong-population failure the rubric calls out: a real figure attached to the wrong statistic. FAIL.

2. The author's own evidence note admits this: "adjusting the cited number to the ledger's exact 76% rather than 57% to stay attached to the correct base. [verify: frame 4 states 76%...]." But the draft copy still says 57%. The note describes a fix that was never applied. A [verify] flag is for a figure the corpus can't confirm; it is not a license to ship a number you already know is wrong. The ledger fully supports 76% — there is nothing to verify. Fix the number, drop the flag.

**O — PASS.** One idea: an agent inherits the deploying engineer's data access, so it can reach data no one scoped to it. Matches the slot angle exactly and ladders to the big idea (the enterprise owns the exposure the vendor hasn't yet let it govern).

**L1 — PASS.** The mechanism is specific to agent identity and inherited permissions. Swap "agent" for a generic service and the inheritance-from-the-engineer claim stops making sense. Sentra is named as a concrete example of the identity-mapping approach, not interchangeable filler.

**L2 — PASS.** A VP of Engineering would respect this. The "runs with that engineer's data access, not the task's" distinction is a real identity-architecture point, not content marketing.

**L3 — PASS.** The "I hadn't considered that" moment: Frame 2's claim that the agent inherits the person's access, not the task's. That reframes an approval a VP thought was scoped as an inheritance they never reviewed. Lands the slot's job.

**R — PASS.** Reads like compressed speech, not a metronome. Frame lengths vary, Frame 4 carries a longer line, CTA grows out of the final beat. The explainer-reel staccato is appropriate to format, not AI hype.

## Edit notes

Single required fix, mechanical:

- Frame 4: change "57%" to "76%." The governance-pace figure in [E18] is 76%; 57% is the unrelated data-reliability number. Final line reads: "76% of data leaders say governance has not kept pace with how AI is already being used. The agents move faster than the permissions."
- Remove the [verify] flag and rewrite the [E18] evidence note to state plainly: frame 4 cites the 76% "governance has not kept pace with usage" figure from [E18]. There is nothing to verify — the ledger supports 76% exactly. Do not ship a number the note itself flags as wrong.

Everything else holds. Re-submit with the corrected figure.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "PASS", "M": "PASS", "F": "PASS", "E": "FAIL",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Frame 4 attaches the wrong figure to the governance claim. It reads '57% of data leaders say governance has not kept pace,' but in [E18] 57% is the data-reliability-as-top-barrier number; the governance-has-not-kept-pace figure is 76%. Change 57% to 76%: 'Seventy-six percent of data leaders say governance has not kept pace with how AI is already being used.' Then delete the [verify] flag and rewrite the [E18] evidence note to state that frame 4 cites the 76% 'governance has not kept pace with usage' figure directly from [E18] — the ledger supports 76% exactly, so there is nothing to verify. Do not publish the 57% figure; the draft's own note already identifies it as the wrong base."}
```
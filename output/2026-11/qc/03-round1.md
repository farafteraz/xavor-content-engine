# Editor's memo — Post 3 (explainer reel)

Overall verdict: **FAIL** on one structural check. The piece is close, the mechanic is genuinely good, but Frame 7 opens with a banned "This is" unveiling.

## Per-check results

**V — Vocabulary: PASS.** No banned words. "Runtime," "credential," "CMDB," "system of record" are precision terms, allowed. No filler-matter words snuck in.

**S — Structures: FAIL.**
- Frame 7: "This is the configuration no license includes" — §6.6 banned, sentence opening with "This is" as an unveiling. Lead with the subject.
- Checked for reframes: Frame 5 "The passport reads the map; it does not draw it" reads like a contrastive negation, but it corrects a specific scope (reads vs. draws the authority map) and is the literal mechanic, not a false insight pivot. Borderline but allowable under the §6.1 exception for correcting specific scope. Note the word "map" also touches §7 metaphor — see M.
- Frame 6 "No mapping, no authority" is a tight parallel, not a banned structure. Fine.

**M — Metaphor: FAIL (borderline, but it tips over).**
- Frame 5: "The passport reads the map; it does not draw it." / Frame 7: "scoped against your live system of record" is literal and fine, but the "map" in Frame 5 and the design note's "reads the map" is a figurative metaphor for the CMDB authority mapping. §7 bans "map/compass" as a metaphor family and bans metaphor framing of abstract work. The CMDB is a literal object; calling it "the map" is a figurative substitution. This reel defaults to zero analogies (under 800 words), so the metaphor is not permitted. Replace "map" with the literal referent.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics/caps in body, no em dashes. Frames are short VO lines, well within reel spec. Caption is 3 sentences.

**E — Evidence: PASS.** Every claim traces.
- Frame 2 "launched October 15 with NVIDIA as design partner" → [E1] date, [E2] NVIDIA design/launch partner. Correct.
- Frame 2 "cryptographically signed credential" → [E1]. Correct.
- Frames 4/6 authority check against CMDB → [E20] "new authority layer for agents and MCP servers at runtime." The CMDB keying is a reasonable read of [E20] plus [E1]; no invented figure. No stats stated, so no denominator risk. Clean.

**O — One thing: PASS.** The post argues: a signed agent credential enforces nothing until you map its permissions against your live CMDB. One idea, matches the slot angle, ladders directly to the Configuration Gap big idea.

**L1 — Interchangeability: PASS.** Swap AI Passport for a generic credential and the piece breaks — the whole mechanic is specific to ServiceNow's CMDB as system of record. The read-arrow from passport check to CMDB is not transposable to another vendor without rework. Good.

**L2 — CTO respect: PASS.** A ServiceNow platform owner would nod at "the passport reads it; it does not draw it." It respects their stack knowledge and does not oversell.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" lands in Frame 5: "An unmapped agent passes identity and fails the check that matters." That reframes the passport from a security feature you buy into a configuration task you still owe. Real.

**R — Rhythm/human: PASS.** Varied line lengths, the VO sounds spoken, the CTA grows from Frame 7 rather than bolting on. Not metronome.

## Edit notes

Two mechanical fixes, both small:

1. **Frame 7, kill the "This is" opener (§6.6).** Rewrite leading with the subject. Example: "The configuration is the part no license includes: every agent's permissions, scoped against your live system of record." Or: "No license includes that configuration — every agent's permissions, scoped against your live system of record." (Watch the em-dash; use a colon or period.)

2. **Remove the "map" metaphor (§7).** Frame 5 "The passport reads the map; it does not draw it" and the design note's "read-arrow" wording. Replace with the literal object. Example for Frame 5: "That answer comes from your configuration. The passport reads the permissions; it does not define them. An unmapped agent passes identity and fails the check that matters." The design note can keep the visual read-arrow concept but describe it literally ("an arrow from the check to the CMDB authority records"); the design note is production direction, not body copy, so it is lower risk, but align the language so the VO stays clean.

Nothing else needs to move. Re-run V/S/M after the two edits and it ships.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "FAIL", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Two mechanical fixes. (1) Frame 7 opens with a banned 'This is' unveiling (§6.6). Rewrite leading with the subject, e.g. 'The configuration is the part no license includes: every agent's permissions, scoped against your live system of record.' Do not introduce an em dash in the fix. (2) Remove the 'map' metaphor (§7, map/compass family; reel is under 800 words so zero-analogy default applies). In Frame 5 replace 'The passport reads the map; it does not draw it' with the literal referent, e.g. 'The passport reads the permissions; it does not define them.' Align the design note wording so it describes the visual literally (an arrow from the check to the CMDB authority records) rather than 'reads the map.' Keep Frame 5's payoff line 'An unmapped agent passes identity and fails the check that matters' intact. Re-run V/S/M after edits; everything else passes."}
```
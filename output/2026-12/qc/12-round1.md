# Editor's memo — Post 12 (video feature)

## Overall verdict: FAIL

One mechanical hit sinks the draft. There's a banned structure in Beat 3. The rest of the draft is strong and should survive a targeted fix.

## Per-check results

**V — Vocabulary: PASS.** Scanned against §5. No banned words. "map/mapping" appears in the CTA but as a literal verb (map your obligation = inventory it), not the banned figurative "roadmap/map/compass" metaphor family. Acceptable.

**S — Structures: FAIL.** Beat 3:

> "This is not a policy you write. It's an output you tag."

This is textbook contrastive negation (§6.1) — "not X, it's Y" — and it also opens with the banned "This is" unveiling (§6.6). Double hit. The contrast here does not correct a specific fact, number, date, name, or scope; it reframes a concept for rhetorical effect, which is exactly the prohibited use.

Beat 2's "It applies to anything placed on the EU market before August 2" is a legitimate scope statement, not a reframe. Clean. No triple bursts, no rule-of-three closers, no slogan tags elsewhere. Beat 4's "Four questions, each with a name next to it" is a count, not a rule-of-three closer. Fine.

**M — Metaphor: PASS.** "The mark travels with the content" is literal (metadata does travel with the file). "find the outputs that still ship bare" — "ship bare" is mild but reads as plain industry usage, not a banned metaphor family or verb. No "think of it as," no banned setups. Clean.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, em dashes, or caps in body copy. The bold is structural scaffolding (beat labels, section headers), not emphasis inside prose sentences — acceptable for a script treatment. No word-count ceiling applies to a 75-second treatment.

**E — Evidence: PASS.** Every claim traces:
- December 2 deadline, Article 50(2), machine-readable mark, pre-August-2 scope → [E13]. Clean.
- "7% of global turnover" → [E15]. [E15] carries a CONFLICT note (7% vs €35M-or-7%), but the 7% figure itself is consistent across both framings, and the draft states only the 7% ceiling, not a merged composite. Acceptable.
- "enforcement powers live since August" → [E14], ledger-supported and disclosed by the author. Fine that it sits outside the slot's listed evidence; it's in the corpus and directly supports the line.
- [E11] used as unquoted posture only — no figure stated on screen. No drift.
No invented specifics.

**O — One thing: PASS.** The post argues: the EU watermarking obligation is past due and the remediation is a concrete labeling task to schedule now. One idea, matches the slot's angle, ladders to the big idea (the control arrives after the capability; the enterprise owns the interval).

**L1 — Interchangeability: PASS.** Swap watermarking for any other obligation and the beats collapse — Article 50(2), machine-readable mark, the metadata-not-pixels distinction, the pre-August-2 scope are all specific to this rule. Not generic.

**L2 — CTO respect: PASS.** The procedural, calm register and the "inventory, not policy" framing read like a peer who has actually done this. No wince.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment is Beat 3's core claim (once de-reframed): the obligation is satisfied at the point of generation in metadata, so it's a tagging task with an owner, not a governance document. A legal-adjacent lead expecting a policy exercise reframes it as an engineering config task. That lands.

**R — Rhythm/human: PASS.** Varied sentence lengths, real spoken cadence, opens on a scene with no throat-clearing, CTA grows out of the final beat. The one weakness is that two lines lean on the same "yours to close" construction (Beat 5: "is yours to close"; echoes the big-idea's "owns the interval") — not a failure, just watch the repetition.

## Edit notes

Single fix required. In Beat 3, rewrite the spoken line to kill the contrastive negation and the "This is" opener. The positive claim is already there — state it directly and lead with the subject.

Replace:
> "This is not a policy you write. It's an output you tag. The mark travels with the content, at the point of generation, in a form a machine can read."

With something like:
> "The obligation is satisfied at the point of generation. Each output carries a machine-readable mark, and that mark travels with the content wherever it goes."

That keeps the insight (it's a generation-time tagging task, not a written policy), removes both banned patterns, and preserves the metadata-not-pixels visual the beat is built around. Do not reintroduce the policy-vs-tag contrast; if you want the "not a policy document" idea, state it as a plain fact elsewhere ("No policy document discharges this; the mark has to be in the output itself") rather than as a not-X-but-Y pivot.

Everything else ships as written.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Beat 3 contains a banned contrastive-negation structure plus a 'This is' unveiling opener: 'This is not a policy you write. It's an output you tag.' Replace with a direct positive statement, e.g. 'The obligation is satisfied at the point of generation. Each output carries a machine-readable mark, and that mark travels with the content wherever it goes.' This preserves the generation-time-tagging insight and the metadata-not-pixels visual while removing both the not-X-but-Y pivot and the 'This is' lead-in. Do not reintroduce the policy-vs-tag contrast as a reframe; if the 'not a policy document' idea is wanted, state it as plain fact ('No policy document discharges this; the mark has to be in the output itself'). No other changes required; all other checks pass."}
```
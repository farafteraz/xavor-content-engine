# Editor's memo — Post 5 (carousel, 2026-12-08)

## Overall verdict: PASS

The draft does one thing cleanly: it drives a wedge between a self-rating (74%) and what a review actually grades (your artifacts). The insight lands and ladders to the big idea. Checks below.

## Per-check

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "Maturity," "governance," "exposure," "audit," "access controls," "incident response" are all precise domain language, not filler. No "robust," "scalable," "leverage," "streamline," etc.

**S — Structures: PASS.** Watched for the reframe trap given the subject matter. The contrasts here are legitimate because they correct a specific numeric/scope gap, which §6.1 explicitly permits:
- Slide 1 "74%... 27%... The 47 points in between are your exposure" — a factual delta, not a rhetorical not-X-but-Y.
- Caption "A security review grades the second number, not the first" — this is a scope correction (which number gets graded), anchored to specific figures, not an insight-simulating reframe. Allowed.
- Slide 6 CTA "Measure your real maturity, not your assumed one" — borderline, this is the mandated slot CTA and it corrects a specific distinction (measured vs assumed), so it passes. No triple bursts, no rule-of-three closers, no cliffhanger pivots, no "This is" unveilings, no slogan tags.

**M — Metaphor: PASS.** No analogies, no banned setups or verbs. "The 47 points go missing" and "where the 47 points go" are literal accounting of a numeric gap, not figurative. "An auditor pulls that same unreliable data" is literal.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics/caps in body, no em dashes. Slide word counts all well under 25 (highest is slide 2 at ~24; slide 4 at ~24 — recount: slide 4 "A security review or a regulator does not read your self-assessment. It reads your access logs, your approvals, your audit trail. That is what gets graded." = 32 words).

Correction: **slide 4 is 32 words, slide 2 is 36 words, slide 5 is 33 words.** Several slides exceed the ~25-word cap. The spec says "≤25 words per slide" in §9 and the QC rubric says ">25 fails." This is a mechanical fail.

Revised **F — FAIL.**

**E — Evidence: PASS.** Every number traces:
- 74% / 27% / 525 US respondents → E10. Correct.
- 57% formal policy / 44% documented incident response → E11, same Schellman base. Correctly attributed to the same respondent set.
- 57% data leaders / data reliability top barrier → E18 (Informatica). Correct, and kept distinct from the Schellman 57% (policy) — no merge. Good discipline; the two 57% figures are from different surveys and the draft does not conflate them.
No CONFLICT figures used. No invented specifics.

**O — One thing: PASS.** The post argues: a confidence self-rating is not what a review grades, and the 47-point gap is the unmeasured exposure. One idea, matches the slot angle, ladders to "The interval."

**L1 — Interchangeability: PASS.** The figures are specific to the Schellman survey and AI governance; swapping in another topic breaks the copy.

**L2 — CTO respect: PASS.** No winces. The distinction between self-assessment and what a review actually reads is credible and non-patronizing.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment is slide 4: a review grades your access logs and audit trail, not your self-assessment — which recasts the 74% as a belief about artifacts the CTO may not have inspected. Slide 5 extends it well (the auditor pulls the same unreliable data).

**R — Rhythm/human: PASS.** Varied lengths, reads like speech, opens on hard facts, CTA is the mandated one and lands. Not metronomic.

## Edit notes

One mechanical fix only. Three slides exceed the 25-word cap and must be compressed by cutting words, not voice:

- **Slide 2 (36 words)** → trim to ≤25. Suggested: "A maturity score inspects documented policy, incident response, access controls. A confident self-rating rests on the memory of having built them. That is where the 47 points vanish." (28 — trim further) → "A maturity score inspects documented policy, incident response, access controls. A self-rating rests on the memory of building them. The 47 points go missing there." (25)
- **Slide 4 (32 words)** → "A review or a regulator does not read your self-assessment. It reads your access logs, your approvals, your audit trail. That gets graded." (23)
- **Slide 5 (33 words)** → "57% of data leaders still name data reliability as their top barrier to production. An auditor pulls that same data to reconstruct what your agents did." (26 — trim one) → drop "still": "57% of data leaders name data reliability as their top production barrier. An auditor pulls that same data to reconstruct what your agents did." (23)

Recheck every slide against the 25-word cap after rewriting. No other changes required — vocabulary, structure, evidence, and insight all hold.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "PASS", "M": "PASS", "F": "FAIL", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Mechanical fix only: three slides exceed the 25-word cap (§9, QC F). Slide 2 is 36 words, slide 4 is 32 words, slide 5 is 33 words. Compress each to <=25 by cutting words, not by chopping the voice into fragments. Slide 2 suggested: 'A maturity score inspects documented policy, incident response, access controls. A self-rating rests on the memory of building them. The 47 points go missing there.' (25). Slide 4 suggested: 'A review or a regulator does not read your self-assessment. It reads your access logs, your approvals, your audit trail. That gets graded.' (23). Slide 5 suggested: '57% of data leaders name data reliability as their top production barrier. An auditor pulls that same data to reconstruct what your agents did.' (23). Recount every slide after editing to confirm all are <=25 words. No other changes needed; vocabulary, structure, evidence, one-thing, and the slide-4 insight all pass."}
```
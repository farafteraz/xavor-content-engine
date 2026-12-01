# Editor's Memo — Post 14 (explainer reel)

**Overall verdict: FAIL** (one structural reframe). The draft is strong, sharp, and mostly spec-clean, but Frame 3 contains a contrastive-negation reframe that the spec bans outright.

## Per-check results

**V — Vocabulary: PASS.** Scanned word by word. No banned vocabulary. "scale" in Frame 7 ("They scale with the agent") is used literally about access limits holding at speed, not as the banned adjective "scalable" and not as figurative business puffery. Acceptable.

**S — Structures: FAIL.**
- Frame 3: "An approval you don't read isn't oversight, it's latency." This is a textbook contrastive negation ("isn't X, it's Y"), §6.1. It is not correcting a specific fact, number, date, name, or scope, so it is not permitted. FAIL.
- Frame 5: "Fewer requests, fewer rubber stamps." Borderline rule-of-three/amputated fragment, but it's a two-item parallel consequence, not a slogan tag or triple. Passes on its own. Note it anyway.
- Everything else reads clean. No cliffhanger pivots, no "This is" unveiling, no setup-and-negate.

**M — Metaphor: PASS.** "rubber stamp" is quoted from the ledger source (E50) and is the mechanism's own name, not an invented analogy. No banned setups, families, or verbs. "holds," "narrow," "touches" are literal.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics/caps in body copy. No em dashes. Each frame is one line, well under any reasonable cap. Eight frames fits the 6–8 range for an explainer reel.

**E — Evidence: PASS.** Both claims trace cleanly.
- Frame 1–2: 50 actions/session, approval fatigue, Uber production data → E50. Correct population, correct framing.
- Frame 5–6: Sentra maps identities, classifies data, agents inherit over-permissive access → E44. Correct.
- No composite claims, no CONFLICT figures stated as single numbers, no drift. E50 and E44 are exactly the slot's two assigned evidence items.

**O — One thing: PASS.** The post argues: when a human approves 50 agent actions a session, oversight is fiction, so the control belongs in access configuration set once, not in the click. One idea, matches the slot angle, ladders to the big idea (the control layer must be built, not performed).

**L1 — Interchangeability: PASS.** Swap Sentra for another identity/data-classification tool and Frames 5–6 still describe the specific mechanism (map identities, classify data, narrow inherited over-permissive access). The post is about a configured access boundary, and the specifics survive the swap by naming the actual failure condition rather than a generic benefit.

**L2 — CTO respect: PASS.** "An approval you don't read isn't oversight, it's latency" is the kind of line a technical exec nods at (the structure is the only problem, not the thought). "Access limits you configure hold at any speed the agent runs" is exactly the register. No wince.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment is Frame 4 into Frame 7: oversight that scales with the person clicking approve cannot keep up with an agent, so the only control that survives machine speed is one decided once in configuration. The reframe from "add a human in the loop" to "the human loop is the bottleneck" is the insight.

**R — Rhythm/human: PASS.** Varied line lengths, real speech cadence, no metronome. Frame 6's longer run ("one approval at a time, faster than anyone can read them") balances the clipped opener. Opens cold on a scene. CTA lands in the assigned register.

## Edit notes

One fix, surgical. Rewrite Frame 3 to kill the "isn't X, it's Y" reframe while keeping the thought (a human can't review at machine speed; an unread approval provides no oversight).

- Current: "You can't review at machine speed. An approval you don't read isn't oversight, it's latency."
- Replace the second sentence with a direct positive claim. Options:
  - "You can't review at machine speed. An approval nobody reads adds delay and nothing else."
  - "You can't review at machine speed, so an unread approval buys latency and calls it governance."
  - "You can't review at machine speed. Each unread approval slows the agent without governing it."

Any of these states the point without the banned contrast. Pick the one with the cleanest cadence against Frames 2 and 4. No other changes required.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Frame 3 contains a banned contrastive-negation reframe (§6.1): 'An approval you don't read isn't oversight, it's latency.' It is not correcting a fact/number/date/name/scope, so it is not permitted. Replace the second sentence with a direct positive claim that keeps the thought (unread approvals provide no oversight at machine speed). Suggested: 'You can't review at machine speed. Each unread approval slows the agent without governing it.' Pick the variant with the cleanest cadence against Frames 2 and 4. No other changes needed; the rest of the reel passes."}
```
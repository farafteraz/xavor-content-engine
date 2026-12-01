# Editor's Memo — Post 2, explainer reel

## Overall verdict: FAIL

The draft is clean on vocabulary, evidence, and formatting, and the central idea is sharp and on-slot. It fails on a structural count: Frame 7 runs a cross-sentence contrastive negation / setup-and-negate pattern, and the overall rhythm leans on a reframe spine that the spec bans. One fixable violation, plus a borderline rhythm note.

## Per-check results

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "sequence," "audit," "attribution," "reconstruct" are all plain and literal. No filler copulas.

**S — Structures: FAIL.**
- Frame 7: "The deployment decision and the governance decision are the same decision. Most teams made them out of order." This is the setup-and-negate / cross-sentence reframe pattern (§6.1, §6.8): state an identity, then pivot to "but most people got it wrong." It's the same shape as the spec's own banned example ("Most teams think they have a hiring problem. They have a standards problem."). The "Most teams made them out of order" is an unearned reframe tag, not a specific correction of a fact.
- Frame 6 opens with "So the control layer goes in first." The "So" as a cliffhanger-adjacent connective is borderline but survives; the real problem is Frame 7.
- Watch also Frame 2 → Frame 3: "You turned it on. The audit... come next quarter. / That order leaves the agent running..." This is legitimate — it's a factual order-of-operations claim, not a rhetorical reframe. Passes.

**M — Metaphor: PASS.** No analogies, no banned setups or verbs. "trail," "record," "watch it" are literal enough in an audit context. No "the X of Y."

**F — Formatting: PASS.** No emojis, hashtags, exclamations, caps, em dashes. The bold on "Angle:", "Copy", frame labels is scaffolding/structural, not body copy. Reel format honored, 8 frames (spec allows 6–8), one line each. Caption is 3 sentences.

**E — Evidence: PASS.** Two claims, both trace:
- Frame 1 / caption: Hunter GA November, pursues goal across sessions for weeks with memory → [E3]. Accurate, no drift.
- Frame 5: "Databricks already sees agent queries outrun human queries inside its own environments" → [E47]. Accurate and correctly scoped to Databricks internal environments, not generalized. Good discipline.
- "three weeks" is framed as an illustration of the long-horizon window, consistent with [E3]'s "weeks," not a stated vendor metric. Acceptable.

**O — One thing: PASS.** The post argues: configure the control layer before the agent goes live, because an audit built after go-live cannot recover the first weeks of agent activity. One idea, matches the slot angle, ladders to the interval thesis.

**L1 — Interchangeability: PASS.** Swap Hunter for a generic agent and Frame 1 loses its force — the specific long-horizon, cross-session, weeks-long memory property of [E3] is what makes "the first three weeks have no trail" land. The Databricks query-crossover fact in Frame 5 is also non-generic. Holds.

**L2 — CTO respect: PASS.** The order-of-operations argument is one a platform owner would respect. No content-marketing wince.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" lands in Frames 3–4: an audit built after go-live has no retroactive reach, so the first weeks of an autonomous agent are permanently un-auditable. That's the non-obvious beat.

**R — Rhythm/human: PASS (with one note).** Frame lengths vary, it reads like speech, the CTA is native to the format. The one weakness is that Frames 6 and 7 both try to deliver the "turn," which makes the ending feel like it lands twice. Fixing Frame 7 (below) also tightens this.

## Edit notes

Fix Frame 7. The current line — "The deployment decision and the governance decision are the same decision. Most teams made them out of order." — uses the banned setup-and-negate/reframe pattern. The big idea's intended CTO takeaway ("the deployment decision and the governance decision are the same decision, and I made them out of order") is the target, but it must be delivered without the "most teams got it wrong" pivot.

Rewrite Frame 7 to state the identity claim directly and let the reader apply it to themselves, e.g.:
- "Turning the agent on and governing it are one decision. The sequence is what you choose." or
- "The go-live date and the audit date are the same date. Set it before the agent runs."

Pick the version that does not restate Frame 6. Right now Frame 6 ("the control layer goes in first") and Frame 7 both carry the conclusion; make Frame 7 the identity statement (deployment = governance) so it adds a beat instead of repeating one. Keep the frame count at 7 or 8 either way — if the rewrite makes Frame 6 and 7 redundant, collapse them and move the CTA up.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Frame 7 uses the banned setup-and-negate / cross-sentence reframe pattern ('The deployment decision and the governance decision are the same decision. Most teams made them out of order.' — identity claim followed by a 'most people got it wrong' pivot, §6.1/§6.8). Delete the 'Most teams made them out of order' reframe tag. State the identity claim directly and let the reader apply it, e.g. 'The go-live date and the audit date are the same date. Set it before the agent runs.' Also resolve redundancy: Frame 6 ('the control layer goes in first') and Frame 7 currently both deliver the conclusion. Make Frame 7 the identity statement (deployment = governance) so it adds a beat rather than repeating Frame 6; if the rewrite leaves them redundant, collapse into one frame and keep total frames at 6-8. Do not reintroduce any 'most teams / most people' construction or any not-X-but-Y shape."}
```
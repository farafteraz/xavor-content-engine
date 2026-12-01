# Editor's Memo — Post 6 (explainer reel)

**Overall verdict: FAIL** (one hard structure violation; the rest is strong).

This is a genuinely good reel. The mechanism lands, the evidence is clean, the CTO-respect and depth checks pass comfortably. But Frame 6 opens with a banned "This is" unveiling, which is a HARD fail under §6.6.

---

## Per-check results

**V — Vocabulary: PASS.** Scanned word by word. No banned terms. "Deploy," "access," "integration," "identity," "classify," "least privilege" are all precise technical language, not filler. No "critical/crucial/important/leverage/seamless" etc.

**S — Structures: FAIL.**
- Frame 6: "This is integration work." — §6.6 banned structure: sentence opening with "This is" as an unveiling. Clear hit.
- Checked the rest for disguised reframes. Frame 1 ("You approved the agent. Did anyone approve what it can reach?") is a question the reader genuinely needs to answer, permitted under §6.2. Frame 2 ("Not the task's access. The person's.") reads close to a contrastive-negation fragment, but it's correcting a specific scope — which access the agent actually runs with versus which it should — and §6.1 explicitly permits contrast to correct scope. It survives, narrowly. Caption's "Those are two different decisions" is a factual claim about two decisions, not a not-X-but-Y reframe. No triple bursts, no rule-of-three closers, no cliffhanger pivots, no slogan tags, no puffery.

**M — Metaphor: PASS.** Zero analogies. "The agents move faster than the permissions" is literal, not a metaphor. No banned verbs (no woven/baked-in/anchored/etc.). "Wired in" in Frame 6 is borderline, but it describes literal technical integration (identity and classification wired into the deploy path), not abstract work — acceptable.

**F — Formatting: PASS.** No emojis, hashtags, exclamations, bold/italics/caps in body, no em dashes. Frame word counts all well under 25. Reel is 7 frames; spec says 6–8 for explainer reels — in range.

**E — Evidence: PASS.** Frame 4's "Seventy-six percent of data leaders say governance has not kept pace" traces cleanly to [E18] ("76% say AI governance has not kept pace with usage"). Denominator checks out — data leaders, Informatica CDO Insights. The inherited-access mechanism and the identity-mapping/classification fix trace to [E44], and Sentra is named as an example of the approach, not endorsed — matches the ledger's framing exactly. No invented specifics, no CONFLICT figures stated as single numbers. Frame 2–3's description of how an agent inherits a person's access is a direct unpacking of [E44]'s "agents with inherited over-permissive access." Good.

**O — One thing: PASS.** The post argues: an agent inherits the deployer's data access, so it can reach data no one decided it should see. One idea, matches the slot angle, ladders to the big idea (the interval, cause-level).

**L1 — Interchangeability: PASS.** The mechanism is specific to identity-based agent access inheritance; swapping Sentra for another vendor still leaves the specific claim (agent runs with the engineer's permissions, not the task's) intact and non-generic. Frame 3's concrete example (ticket-summary agent reaching payroll/source/customer records) is not swappable boilerplate.

**L2 — CTO respect: PASS.** No wince. The distinction between the person's access and the task's access is exactly the kind of mechanism a security/identity lead respects.

**L3 — Cognitive depth: PASS.** The "I hadn't considered that" moment is Frame 2: "it runs with that engineer's data access. Not the task's access. The person's." That reframes the deploy decision as an unexamined inheritance of a human's permission set. Delivers the slot's intended realization.

**R — Rhythm/human: PASS.** Varied frame lengths, real spoken cadence, opens without throat-clearing, CTA lands naturally in the "now" register. Not metronomic. Reads like a person wrote it.

---

## Edit notes

One surgical fix. Everything else ships as-is.

- **Frame 6:** rewrite to drop the "This is" unveiling (§6.6). Lead with the subject. Replace "This is integration work. Identity, data classification, least privilege, wired in before the agent goes live." with a direct statement, e.g.: "Closing that gap is integration work: identity, data classification, and least privilege, set before the agent goes live." Or: "The work is integration. Map identity, classify the data, grant least privilege, all before the agent goes live." Either leads with the subject and keeps the voice.

No other changes required.

```json
{"verdict": "FAIL",
 "checks": {"V": "PASS", "S": "FAIL", "M": "PASS", "F": "PASS", "E": "PASS",
            "O": "PASS", "L1": "PASS", "L2": "PASS", "L3": "PASS", "R": "PASS"},
 "verify_flags": [],
 "edit_notes": "Fix Frame 6 only. It opens with a banned 'This is' unveiling (§6.6). Replace 'This is integration work. Identity, data classification, least privilege, wired in before the agent goes live.' with a direct statement that leads with the subject, e.g. 'Closing that gap is integration work: identity, data classification, and least privilege, set before the agent goes live.' Keep everything else unchanged; the rest of the reel passes all checks."}
```
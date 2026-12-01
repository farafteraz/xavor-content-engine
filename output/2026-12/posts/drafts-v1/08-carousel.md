# Post 8 — 2026-12-11 — carousel
**Angle:** Closing the interval is four configuration jobs done before go-live: identity, data access, cost attribution, and audit, all of it integration work the vendor has not yet shipped.

## Caption
You turned the agent on. The governance to run it safely is still in beta, Q4, or next year. So the four controls that matter get configured by whoever integrates the stack, and they get configured before go-live, not after the first incident. Here is the order.

## Copy

**Slide 1:**
You decided to deploy agents. The vendor controls to govern them arrive next year. Four jobs close that gap, and all four happen before go-live.

**Slide 2:**
Identity first. An agent acts under permissions it inherited, often far wider than its task. Sentra maps identities so an agent reaches only what its job needs.

**Slide 3:**
Then data access. Scope the agent to the exact tables and documents it requires. Over-permissive access is the default no platform clears for you.

**Slide 4:**
Then cost attribution. Databricks Unity Gateway governs agents and tools as securable objects and flags wasted tokens. You still have to wire spend back to the agent that spent it.

**Slide 5:**
Then audit. Oracle AI Governance is planned, not shipped. Until it lands, you decide what every agent action logs and who answers for it.

**Slide 6:**
Configure the four before you go live. The deployment decision and the governance decision are one decision. Get in touch.

## Evidence used
- [E44]: Sentra maps identities and classifies data so agents access only what a task needs, addressing inherited over-permissive access (Slides 2 and 3).
- [E46]: Databricks Unity Gateway governs agents and tools as securable objects; Insights flags wasted tokens (Slide 4).
- [E9]: Oracle AI Governance planned, not GA, as of November 2026 (Slide 5).

## Design note
Number each middle slide 1 through 4 in a consistent corner so the sequence reads as an ordered checklist, not four loose points. Keep one accent color for the step number and a neutral field for the sentence; no icons.
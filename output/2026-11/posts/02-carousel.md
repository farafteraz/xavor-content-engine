<!-- QC: PASS after 1 round(s) -->

# Post 2 — 2026-11-03 — carousel
**Angle:** Before an agent reaches production it needs an identity, an authority scope, and a credential that verifies at runtime, and almost no enterprise has mapped this against its CMDB.

## Caption
Your stack probably has the credential layer already. What it does not have is a map of which agent is allowed to do what, checked against the CMDB at runtime. That map is the work.

## Copy

**Slide 1:**
You turned on agents in 2025. Can you name who each one is, what it is allowed to do, and where that authority is enforced?

**Slide 2:**
Most enterprises cannot. 31% centrally manage or enforce agent access, so the rest run agents whose authority lives nowhere a system can check it (State of Enterprise File Data 2026).

**Slide 3:**
Before capability comes identity. An agent in production needs three things: a name in the CMDB, a defined authority scope, and a credential that verifies when it acts.

**Slide 4:**
ServiceNow AI Passport signs that credential and checks it at runtime, built with NVIDIA on OpenShell. The control shipped in October. The mapping behind it did not.

**Slide 5:**
Someone has to tie each agent to its CMDB record and its permission set before the credential enforces anything real. That is configuration, and no license includes it.

**Slide 6:**
Map your agent authority now. We work the ServiceNow-NVIDIA integration seam where that mapping lives. Get in touch.

## Evidence used
- [E15]: 31% centrally manage or enforce agent access (State of Enterprise File Data 2026), used on slide 2 against the full population the ledger states.
- [E1]: ServiceNow AI Passport, signed runtime agent credentials, October 2026 — slide 4.
- [E2]: AI Passport co-launched with NVIDIA on OpenShell/Open Agent Safety Platform — slide 4.
- [E7]: OpenShell as the secure runtime named on slide 4.
- [E52]: agent catalog hygiene and lifecycle debate among architects — informs the identity-before-capability framing on slides 1 and 3.
- [E53]: "before you ask what an agent can do, ask who it is" — shapes slide 3.
- [E20]: ServiceNow-NVIDIA integration seam and AI Passport as the authority layer — slide 6.
- No [verify] flags.

## Design note
Plain dark slides, one short line of enforced hierarchy per slide: a small agent glyph on slide 3 tied by a thin line to three labels (name, scope, credential). Keep the CMDB reference as clean typography, not an org chart.
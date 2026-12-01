<!-- QC: PASS after 2 round(s) -->

# Post 13 — 2026-12-22 — case-study carousel
**Angle:** An agent governed before launch has identity, data access, cost, and audit configured as securable objects, and that configuration is the deliverable.

## Caption
Governance is configuration work, and it belongs before the first prompt runs. Identity, data access, cost, and audit get set up as securable objects, then the agent goes live. Here is what that sequence looks like.

## Copy

**Slide 1:**
An agent reads data the moment it runs. So the controls get configured first: identity, data access, cost, and audit, before the first prompt.

**Slide 2:**
Start with identity. An agent inherits whatever permissions it is handed, and most arrive over-permissive. Using identity-mapping tooling like Sentra, we scope access to what the task needs (E44).

**Slide 3:**
Then data access. Classify the data, bind the agent to the classes its job requires, block the rest. Configuring that boundary before launch is the work (E44).

**Slide 4:**
Register the agent, its tools, its skills, and its MCP servers as securable objects. In Databricks Unity Gateway, we set a policy on each one before go-live (E46).

**Slide 5:**
Cost and audit in the same pass. Unity Gateway Insights (Beta) analyzes agent usage and wasted tokens; we wire that visibility in before the agent runs (E46).

**Slide 6:**
The configuration is the deliverable. Stand up your control layer before launch. Get in touch.

## Evidence used
- [E44]: Sentra maps identities and classifies data so agents access only necessary information, addressing inherited over-permissive access. Used for slides 2 and 3; named as tooling Xavor configures, not Xavor's own product.
- [E46]: Databricks Unity Gateway governs models, agents, MCP servers, tools, and skills as securable objects; Unity Gateway Insights (Beta) analyzes agent usage and wasted tokens. Used for slides 4 and 5; Insights named as Beta, cost visibility framed as the thing we configure, not an audit-log claim.
- [E9]: Oracle AI Governance not GA as of November 2026. Informs the premise that the control layer is integration work, not yet a vendor-complete product; not quoted directly.
- No [verify] flags.

## Design note
Keep a running progress rail across the top of slides 2–5 labeled identity, data access, cost, audit, filling left to right so the viewer reads the sequence as order of operations. Monochrome base with one accent color on the active step; full sentences in a clean sans, no icon clutter.
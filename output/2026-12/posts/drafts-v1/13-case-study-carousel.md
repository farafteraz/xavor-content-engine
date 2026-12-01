# Post 13 — 2026-12-22 — case-study carousel
**Angle:** An agent governed before launch has identity, data access, cost, and audit configured as securable objects, and that configuration is the deliverable, not a cleanup pass.

## Caption
Most agents go live, then get governed. We do it in the other order: identity, data access, cost, and audit configured as securable objects before the first prompt runs. Here is what that sequence looks like.

## Copy

**Slide 1:**
An agent you can govern after launch is an agent that already touched data it shouldn't. We configure the controls before it runs.

**Slide 2:**
Start with identity. An agent inherits whatever permissions it's handed, and most arrive over-permissive. We map each identity and scope access to what the task needs (E44).

**Slide 3:**
Then data access. Classify the data, bind the agent to the classes its job requires, and block the rest. The agent reads what it should, nothing wider (E44).

**Slide 4:**
Register the agent, its tools, its skills, and its MCP servers as securable objects in Unity Gateway. Each one carries a policy, not a hope (E46).

**Slide 5:**
Cost and audit come in the same pass. Usage and wasted tokens are visible per agent from day one (E46), and every action it takes is already logged for review.

**Slide 6:**
This configuration is the deliverable, not a cleanup pass. Stand up your control layer before launch. Get in touch.

## Evidence used
- [E44]: Sentra maps identities and classifies data so agents access only necessary information, addressing inherited over-permissive access. Used for slides 2 and 3 (identity scoping, data classification).
- [E46]: Databricks Unity Gateway governs models, agents, MCP servers, tools, and skills as first-class securable objects; Unity Gateway Insights (Beta) analyzes agent usage and wasted tokens. Used for slides 4 and 5 (securable objects, cost visibility).
- [E9]: Oracle AI Governance not GA as of November 2026. Informs the premise that the control layer is integration work, not yet a vendor-complete product; not quoted directly.
- No [verify] flags.

## Design note
Keep a running progress rail across the top of slides 2–5 labeled identity, data access, cost, audit, filling left to right so the viewer reads the sequence as order of operations. Monochrome base with one accent color on the active step; full sentences in a clean sans, no icon clutter.
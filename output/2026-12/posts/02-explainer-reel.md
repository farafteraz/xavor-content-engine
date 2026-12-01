<!-- QC: PASS after 3 round(s) -->

# Post 2 — 2026-12-02 — explainer reel
**Angle:** The control layer is configured first because you cannot audit what an autonomous agent already did for three weeks before you built the audit.

## Caption
Salesforce Hunter runs toward a goal for weeks at a time. If your audit trail starts after it ships, the first three weeks have no trail. Sequence the controls first.

## Copy

Frame 1: Salesforce Hunter went GA in November. It pursues a goal across sessions, for weeks, with its own memory.

Frame 2: You turned it on. The audit, the access rules, the cost attribution come next quarter.

Frame 3: That order leaves the agent running for three weeks before the audit exists to watch it.

Frame 4: You cannot reconstruct what it accessed, what it spent, or what it decided. The record starts after the work.

Frame 5: Databricks already sees agent queries outrun human queries inside its own environments. Every one of those runs with no trail is a record you cannot get back.

Frame 6: So the control layer goes in first. Identity, data access, cost, audit, configured before go-live, not swept up after it.

Frame 7: The go-live date and the audit date are the same date. Set it before the agent runs.

Frame 8: Sequence your controls first. Get in touch.

## Evidence used
- [E3]: Salesforce Hunter, first agent on the long-horizon runtime with memory across sessions and durable execution, GA November 2026. Used in Frame 1 and the caption.
- [E47]: Databricks internal environments show agent-driven query volume surpassing human-driven queries. Used in Frame 5.
- No [verify] flags used.

## Design note
Plain type on a dark field, one line per frame, no icons. Frame 3 carries the turn, so give it slightly more space and hold it a beat longer on screen than the others.
<!-- QC: PASS after 3 round(s) -->

# Post 6 — 2026-12-09 — explainer reel
**Angle:** Most agents inherit the over-permissive access of whoever stood them up, so an agent you trust can reach data no one decided it should see.

## Caption
You decided to deploy the agent. You never decided what it could read. Those are two different decisions, and the second one defaulted to the access of whoever built it.

## Copy
Frame 1:
You approved the agent. Did anyone approve what it can reach?

Frame 2:
When an engineer stands up an agent, it runs with that engineer's data access. Not the task's access. The person's.

Frame 3:
So an agent built to summarize tickets can often read payroll, source code, and customer records nobody meant to hand it.

Frame 4:
Seventy-six percent of data leaders say governance has not kept pace with how AI is already being used. The agents move faster than the permissions.

Frame 5:
The fix is identity-level: map who the agent is, classify the data, and grant only what the task needs. That is how tools like Sentra scope agent access.

Frame 6:
Closing that gap is integration work: identity, data classification, and least privilege, set before the agent goes live.

Frame 7:
Audit what your agents can actually reach now. Get in touch.

## Evidence used
- [E44]: used for the inherited over-permissive access mechanism and the identity-mapping/data-classification fix (Sentra named as an example of the approach, not endorsed).
- [E18]: frame 4 cites the 76% "AI governance has not kept pace with usage" figure directly from this entry. The ledger supports 76% exactly, so there is nothing to verify.

## Design note
Clean type-on-dark frames, one idea per frame, no icons. Frame 3 gets a muted visual contrast: a plain ticket-summary label beside a greyed list of "payroll, source code, customer records" to show the reach the agent wasn't meant to have.
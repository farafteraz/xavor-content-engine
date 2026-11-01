<!-- QC: PASS after 2 round(s) -->

# Post 6 — 2026-11-11 — explainer reel
**Angle:** Most GPU spend sits idle and unattributed, measured at roughly 5% utilization across 23,000 clusters, because no one configured spend to trace back to the workload that caused it.

## Caption
Your AI invoice is sorted by API key. A key owns no budget, so the idle GPU problem stays invisible until someone wires spend back to the workload that caused it.

## Copy

**Frame 1:**
Across 23,000 Kubernetes clusters, average enterprise GPU utilization sits near 5%. You are paying for the other 95%.

**Frame 2:**
The GPUs run fine. The invoice just never learns which workload burned the time.

**Frame 3:**
The bill arrives sorted by API key. A key doesn't own a budget. A business unit does, and it never sees the number.

**Frame 4:**
So the idle spend hides in unattributed infrastructure. You can't cut what you can't trace, and you can't trace what nothing meters.

**Frame 5:**
Over half of FinOps teams running AI name the same top challenge: understanding the full scope of their AI spend. The meters exist. The wiring doesn't.

**Frame 6:**
Configure attribution first. Then every idle GPU has a name, an owner, and a reason to exist or go.

**Frame 7:**
Trace your GPU spend to a workload now. Get in touch.

## Evidence used
- [E26]: Cast AI figure, 23,000 Kubernetes clusters, ~5% average GPU utilization, 95% idle — used verbatim with its Cast AI scope (frames 1-2), honoring the conflict guardrail against [E27].
- [E50]: Invoices show spend by API key not business unit; "understanding the full scope of AI spending" cited by 53.4% of FinOps teams — used in frames 3 and 5 (stated as "over half" to stay honest to 53.4%).
- [E29]: Unattributed RAG/agent infrastructure spend — informs the "unattributed infrastructure" framing in frame 4, used as a concept rather than a quoted percentage.

## Design note
Open on a single large number, 5%, with the remaining 95% rendered as dimmed, empty rack space that stays on screen as the frames advance. Keep the invoice frame literal: a plain line item reading "api-key-7f3c" with no owner column, so the missing attribution is the visual.
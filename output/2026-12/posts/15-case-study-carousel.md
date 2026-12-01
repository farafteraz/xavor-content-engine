<!-- QC: NEEDS HUMAN after 3 round(s) | verify: Slide 5 'attribution at the identity layer / before deployment': E57 (Oracle Cost Advisor, limited availability) supports cost consolidation existing now but not the identity-layer mechanism or pre-deployment timing; confirm against E44 (Sentra identity mapping) or soften the mechanism claim before publishing. -->

# Post 15 — 2026-12-25 — case-study carousel
**Angle:** An agent running autonomously for weeks with no chargeback is the interval on the cost line, and attribution by agent and workload is configurable before that bill arrives.

## Caption
This year AI spend became the top FinOps concern, and most buyers still cannot say which agent spent what. An autonomous agent can run for weeks before the invoice explains itself. The time to tag spend by agent and workload is before you turn the agent on. After the first month-long run, you are reconstructing the bill instead of reading it.

## Copy
**Slide 1:**
You approved the agent. You did not approve a line item that runs for weeks and reports back as one number at month end.

**Slide 2:**
AI spend crossed a line this year. 98% of FinOps teams now manage it, up from 63%. GPU cost is the top concern for AI-first orgs.

**Slide 3:**
Where the money goes is harder than how much. GPU utilization averages about 5%. You pay for the reservation while the agent runs, not the work.

**Slide 4:**
73% of organizations overran their 2026 AI cost projections. An agent pursuing a goal for weeks with no per-agent attribution is why. The overrun lands on the board unnamed.

**Slide 5:**
Attribution is a configuration step at the identity layer. Tag spend by agent, team, and workload before deployment, and the first invoice reads as a chargeback.

**Slide 6:**
Put chargeback on every agent now. Get in touch.

## Evidence used
- [E23]: 98% of FinOps teams manage AI spend, up from 63% (slide 2).
- [E25]: GPU spend is the #1 FinOps concern for AI-first organizations for the first time (slide 2).
- [E26]: enterprise GPU utilization averages ~5%, 95% idle (slide 3).
- [E27]: 73% of organizations exceeded AI cost projections in 2026 (slide 4).
- [E57]: basis for consolidating usage/spend into attribution; informs slide 5's claim that chargeback-level tagging is available now. No figure cited.

## Design note
Keep a single running cost counter visible across slides 1 through 4, climbing with no label, then resolving into a clean itemized line on slide 5. Plain type on dark background, one number pulled large per slide.
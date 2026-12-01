# Content Calendar — December 2026

## The big idea (one line, restated)
The platforms shipped autonomous agents this quarter and the controls to run them safely arrive next year, and the enterprise owns the exposure in the interval between.

---

## Week 1: The interval opens (2026-12-01 to 2026-12-07)
Week 1 names the gap: capability shipped this quarter, controls lag to next year, and the reader owns what happens in between. The anchor article states the thesis; the supporting posts make the gap concrete on cost and order-of-operations so the rest of the month has a fixed point to develop.

**Post 01 — 2026-12-01 — article**
- **territory**: N1
- **job**: makes a CTO realize the deployment decision and the governance decision were the same decision, and they made them out of order.
- **angle**: You configure identity, data access, cost, and audit before an autonomous agent goes live, because the vendor control planes that would do it for you are still beta or Q1 2027.
- **audience**: CTOs, VPs of Engineering who have already committed to agent deployment.
- **cta**: Close the interval before your next agent goes live. Get in touch.
- **evidence**: ["E1", "E3", "E7", "E9"]
- **why_this_slot**: The month opens by naming the interval in full long-form prose, giving every later post a thesis to ladder to.

**Post 02 — 2026-12-02 — explainer reel**
- **territory**: N1
- **job**: makes a VP of Engineering question the order in which their agent rollout sequenced controls versus go-live.
- **angle**: The control layer is configured first because you cannot audit what an autonomous agent already did for three weeks before you built the audit.
- **audience**: VPs of Engineering, platform owners running Agentforce, ServiceNow, or Databricks.
- **cta**: Sequence your controls first. Get in touch.
- **evidence**: ["E3", "E46"]
- **why_this_slot**: A short, sharp restatement of the article's order-of-operations claim, reaching the scroll audience the day after the anchor.

**Post 03 — 2026-12-03 — carousel**
- **territory**: N4
- **job**: makes a CTO ask whether they can attribute a single dollar of this year's AI spend to a specific agent or workload.
- **angle**: AI cost became the top FinOps concern this year while 95% of paid GPU time sits idle, which means most buyers are billed for agents they cannot account for.
- **audience**: CTOs, VPs of Data, FinOps leads.
- **cta**: Put a cost owner on every agent. Get in touch.
- **evidence**: ["E25", "E26", "E27", "E23"]
- **why_this_slot**: Cost is the interval showing up on the board's line, so week 1 grounds the abstract thesis in a number the CFO already sees.

**Post 04 — 2026-12-04 — static**
- **territory**: N4
- **job**: makes a VP of Data stop on the gap between what their GPU bill says and what their GPUs do.
- **angle**: Enterprise GPU utilization averages roughly 5%, so 95% of what the AI budget buys produces nothing.
- **audience**: VPs of Data, infrastructure and FinOps leads.
- **cta**: Find your idle 95% now. Get in touch.
- **evidence**: ["E26", "E27"]
- **why_this_slot**: One image, one number to end week 1, letting the utilization stat carry itself into the weekend scroll.

---

## Week 2: The confidence gap (2026-12-08 to 2026-12-14)
Week 2 develops the first territory of the interval: buyers believe they govern their agents and the maturity data says most do not. The arc moves from "the gap exists" to "you are probably standing in it," using self-assessment versus reality and the inherited-access problem.

**Post 05 — 2026-12-08 — carousel**
- **territory**: N2
- **job**: makes a CTO who assumed they would pass an AI audit reconsider the distance between belief and maturity.
- **angle**: 74% of organizations believe they could pass an AI audit and 27% describe their governance as fully mature, and the 47-point gap is the exposure.
- **audience**: CTOs, VPs of Engineering, heads of AI governance.
- **cta**: Measure your real maturity, not your assumed one. Get in touch.
- **evidence**: ["E10", "E11", "E18"]
- **why_this_slot**: The 74-versus-27 number opens the confidence-gap arc with a self-assessment contrast the reader applies to themselves.

**Post 06 — 2026-12-09 — explainer reel**
- **territory**: N2
- **job**: makes a VP of Engineering see that an agent they deployed likely inherited more data access than anyone granted it.
- **angle**: Most agents inherit the over-permissive access of whoever stood them up, so an agent you trust can reach data no one decided it should see.
- **audience**: VPs of Engineering, security and identity leads.
- **cta**: Audit what your agents can actually reach. Get in touch.
- **evidence**: ["E44", "E18"]
- **why_this_slot**: Turns the maturity gap into a concrete mechanism, the inherited-access problem, so the week moves from statistic to cause.

**Post 07 — 2026-12-10 — video feature**
- **territory**: N5
- **job**: makes a CTO see that physical AI carries the same interval, and that Xavor builds the integration layer the robot vendor leaves open.
- **angle**: The robot vendor ships the robot and leaves the edge AI, sensor integration, and safety layer open, and Navi is proof Xavor builds that layer rather than describing it.
- **audience**: CTOs, VPs of Engineering, transformation leads curious about physical AI.
- **cta**: See the integration layer above the robot. Get in touch.
- **evidence**: ["E31", "E33", "E37"]
- **why_this_slot**: Mid-month proof that the interval is a pattern, not a software accident, shown through Navi while physical-AI news is fresh.

**Post 08 — 2026-12-11 — carousel**
- **territory**: N1
- **job**: makes a platform owner realize the four things that close the interval are configuration tasks they can name and schedule.
- **angle**: Closing the interval is four configuration jobs done before go-live: identity, data access, cost attribution, and audit, and all four are integration work the vendor has not yet shipped.
- **audience**: Platform owners, VPs of Engineering on Agentforce, ServiceNow, Databricks.
- **cta**: Configure the four before you go live. Get in touch.
- **evidence**: ["E9", "E46", "E44"]
- **why_this_slot**: Gives the thesis a concrete, ordered checklist, bridging the confidence-gap week back to the control-layer answer.

---

## Week 3: The failure is upstream (2026-12-15 to 2026-12-21)
Week 3 develops the second territory and lands the deeper proof-of-thesis article: the interval is widest where the data is weakest, and most agent pilots die on the data layer, not the model. The regulatory deadline enters here as fact, not threat.

**Post 09 — 2026-12-15 — article**
- **territory**: N3
- **job**: makes a CTO stop blaming the model for a stalled pilot and look at the data foundation underneath it.
- **angle**: The 86-89% of agent pilots that die moving to production die because the data foundation cannot support them, not because the model is wrong.
- **audience**: CTOs, VPs of Data, VPs of Engineering with stalled pilots.
- **cta**: Fix the data layer before the next pilot. Get in touch.
- **evidence**: ["E16", "E17", "E19", "E20"]
- **why_this_slot**: The second anchor article lands the proof-of-thesis: the interval has a location, and it is upstream of the model.

**Post 10 — 2026-12-16 — explainer reel**
- **territory**: N3
- **job**: makes a VP of Data feel the mismatch between how many are scaling agents and how few have data ready for them.
- **angle**: 40% of large companies now scale AI agents while 7% say their data is completely ready, which is the gap pilots fall into on the way to production.
- **audience**: VPs of Data, data platform leads.
- **cta**: Close the readiness gap before you scale. Get in touch.
- **evidence**: ["E22", "E19", "E20"]
- **why_this_slot**: Compresses the article's thesis into one number pairing, reaching the scroll audience right after the long-form proof.

**Post 11 — 2026-12-17 — carousel**
- **territory**: N3
- **job**: makes a VP of Engineering recognize the named blockers that kill pilots are organizational, not technical.
- **angle**: Pilots die on data integration complexity, output quality degradation, and unclear ownership, and none of the three is a model problem.
- **audience**: VPs of Engineering, product and data leads.
- **cta**: Name your pilot's real blocker. Get in touch.
- **evidence**: ["E17", "E16"]
- **why_this_slot**: Names the blockers the article argued, giving the reader a diagnostic they can run on their own stalled work.

**Post 12 — 2026-12-18 — video feature**
- **territory**: N2
- **job**: makes a CTO treat the EU AI Act watermarking obligation as a dated configuration task already past due.
- **angle**: The EU AI Act machine-readable marking obligation took effect December 2, so for generative systems in the EU market the remediation is a concrete labeling task to schedule now.
- **audience**: CTOs, heads of AI governance, legal-adjacent engineering leads in EU-facing orgs.
- **cta**: Map your watermarking obligation now. Get in touch.
- **evidence**: ["E13", "E15", "E11"]
- **why_this_slot**: The deadline has passed, so the post lands as remediation fact in the confidence-gap arc, never as a countdown threat.

---

## Week 4: Close the interval (2026-12-22 to 2026-12-28)
Week 4 lands the proof and converts. Case studies show the control layer and the data layer built in practice, the approval-fatigue and cost-owner posts sharpen the stakes one last time, and the CTAs move from "consider" to "engage."

**Post 13 — 2026-12-22 — case-study carousel**
- **territory**: N1
- **job**: makes a CTO believe the control layer is something that gets built before go-live, because here is what building it looks like.
- **angle**: An agent governed before launch has identity, data access, cost, and audit configured as securable objects, and that configuration is the deliverable, not a cleanup pass.
- **audience**: CTOs, VPs of Engineering evaluating a governance partner.
- **cta**: Stand up your control layer before launch. Get in touch.
- **evidence**: ["E46", "E44", "E9"]
- **why_this_slot**: The conversion week opens with proof that the control-layer thesis is deliverable work, not a slogan.

**Post 14 — 2026-12-23 — explainer reel**
- **territory**: N2
- **job**: makes a VP of Engineering see that human oversight becomes a rubber stamp when agents request 50 approvals a session.
- **angle**: When users approve 50 or more agent actions per session, oversight stops being governance, so the control has to sit in configuration, not in the human clicking approve.
- **audience**: VPs of Engineering, security and operations leads.
- **cta**: Move oversight into configuration. Get in touch.
- **evidence**: ["E50", "E44"]
- **why_this_slot**: Sharpens why the control layer must be built, not performed, right before the final conversion posts.

**Post 15 — 2026-12-25 — case-study carousel**
- **territory**: N4
- **job**: makes a CTO ask for cost attribution by agent, team, and workload as a line item in the next build.
- **angle**: An agent running autonomously for weeks with no chargeback is the interval on the cost line, and attribution by agent and workload is configurable before that bill arrives.
- **audience**: CTOs, VPs of Data, FinOps leads.
- **cta**: Put chargeback on every agent now. Get in touch.
- **evidence**: ["E26", "E27", "E57", "E23"]
- **why_this_slot**: The month closes by converting the cost territory into a proof-led ask, tying the board's cost line back to the interval it opened on.

---

```json
{"posts": [{"n": 1, "date": "2026-12-01", "format": "article", "territory": "N1", "job": "makes a CTO realize the deployment decision and the governance decision were the same decision, and they made them out of order.", "angle": "You configure identity, data access, cost, and audit before an autonomous agent goes live, because the vendor control planes that would do it for you are still beta or Q1 2027.", "audience": "CTOs, VPs of Engineering who have already committed to agent deployment.", "cta": "Close the interval before your next agent goes live. Get in touch.", "evidence": ["E1", "E3", "E7", "E9"], "why_this_slot": "The month opens by naming the interval in full long-form prose, giving every later post a thesis to ladder to."},
{"n": 2, "date": "2026-12-02", "format": "explainer reel", "territory": "N1", "job": "makes a VP of Engineering question the order in which their agent rollout sequenced controls versus go-live.", "angle": "The control layer is configured first because you cannot audit what an autonomous agent already did for three weeks before you built the audit.", "audience": "VPs of Engineering, platform owners running Agentforce, ServiceNow, or Databricks.", "cta": "Sequence your controls first. Get in touch.", "evidence": ["E3", "E46"], "why_this_slot": "A short, sharp restatement of the article's order-of-operations claim, reaching the scroll audience the day after the anchor."},
{"n": 3, "date": "2026-12-03", "format": "carousel", "territory": "N4", "job": "makes a CTO ask whether they can attribute a single dollar of this year's AI spend to a specific agent or workload.", "angle": "AI cost became the top FinOps concern this year while 95% of paid GPU time sits idle, which means most buyers are billed for agents they cannot account for.", "audience": "CTOs, VPs of Data, FinOps leads.", "cta": "Put a cost owner on every agent. Get in touch.", "evidence": ["E25", "E26", "E27", "E23"], "why_this_slot": "Cost is the interval showing up on the board's line, so week 1 grounds the abstract thesis in a number the CFO already sees."},
{"n": 4, "date": "2026-12-04", "format": "static", "territory": "N4", "job": "makes a VP of Data stop on the gap between what their GPU bill says and what their GPUs do.", "angle": "Enterprise GPU utilization averages roughly 5%, so 95% of what the AI budget buys produces nothing.", "audience": "VPs of Data, infrastructure and FinOps leads.", "cta": "Find your idle 95% now. Get in touch.", "evidence": ["E26", "E27"], "why_this_slot": "One image, one number to end week 1, letting the utilization stat carry itself into the weekend scroll."},
{"n": 5, "date": "2026-12-08", "format": "carousel", "territory": "N2", "job": "makes a CTO who assumed they would pass an AI audit reconsider the distance between belief and maturity.", "angle": "74% of organizations believe they could pass an AI audit and 27% describe their governance as fully mature, and the 47-point gap is the exposure.", "audience": "CTOs, VPs of Engineering, heads of AI governance.", "cta": "Measure your real maturity, not your assumed one. Get in touch.", "evidence": ["E10", "E11", "E18"], "why_this_slot": "The 74-versus-27 number opens the confidence-gap arc with a self-assessment contrast the reader applies to themselves."},
{"n": 6, "date": "2026-12-09", "format": "explainer reel", "territory": "N2", "job": "makes a VP of Engineering see that an agent they deployed likely inherited more data access than anyone granted it.", "angle": "Most agents inherit the over-permissive access of whoever stood them up, so an agent you trust can reach data no one decided it should see.", "audience": "VPs of Engineering, security and identity leads.", "cta": "Audit what your agents can actually reach. Get in touch.", "evidence": ["E44", "E18"], "why_this_slot": "Turns the maturity gap into a concrete mechanism, the inherited-access problem, so the week moves from statistic to cause."},
{"n": 7, "date": "2026-12-10", "format": "video feature", "territory": "N5", "job": "makes a CTO see that physical AI carries the same interval, and that Xavor builds the integration layer the robot vendor leaves open.", "angle": "The robot vendor ships the robot and leaves the edge AI, sensor integration, and safety layer open, and Navi is proof Xavor builds that layer rather than describing it.", "audience": "CTOs, VPs of Engineering, transformation leads curious about physical AI.", "cta": "See the integration layer above the robot. Get in touch.", "evidence": ["E31", "E33", "E37"], "why_this_slot": "Mid-month proof that the interval is a pattern, not a software accident, shown through Navi while physical-AI news is fresh."},
{"n": 8, "date": "2026-12-11", "format": "carousel", "territory": "N1", "job": "makes a platform owner realize the four things that close the interval are configuration tasks they can name and schedule.", "angle": "Closing the interval is four configuration jobs done before go-live: identity, data access, cost attribution, and audit, and all four are integration work the vendor has not yet shipped.", "audience": "Platform owners, VPs of Engineering on Agentforce, ServiceNow, Databricks.", "cta": "Configure the four before you go live. Get in touch.", "evidence": ["E9", "E46", "E44"], "why_this_slot": "Gives the thesis a concrete, ordered checklist, bridging the confidence-gap week back to the control-layer answer."},
{"n": 9, "date": "2026-12-15", "format": "article", "territory": "N3", "job": "makes a CTO stop blaming the model for a stalled pilot and look at the data foundation underneath it.", "angle": "The 86-89% of agent pilots that die moving to production die because the data foundation cannot support them, not because the model is wrong.", "audience": "CTOs, VPs of Data, VPs of Engineering with stalled pilots.", "cta": "Fix the data layer before the next pilot. Get in touch.", "evidence": ["E16", "E17", "E19", "E20"], "why_this_slot": "The second anchor article lands the proof-of-thesis: the interval has a location, and it is upstream of the model."},
{"n": 10, "date": "2026-12-16", "format": "explainer reel", "territory": "N3", "job": "makes a VP of Data feel the mismatch between how many are scaling agents and how few have data ready for them.", "angle": "40% of large companies now scale AI agents while 7% say their data is completely ready, which is the gap pilots fall into on the way to production.", "audience": "VPs of Data, data platform leads.", "cta": "Close the readiness gap before you scale. Get in touch.", "evidence": ["E22", "E19", "E20"], "why_this_slot": "Compresses the article's thesis into one number pairing, reaching the scroll audience right after the long-form proof."},
{"n": 11, "date": "2026-12-17", "format": "carousel", "territory": "N3", "job": "makes a VP of Engineering recognize the named blockers that kill pilots are organizational, not technical.", "angle": "Pilots die on data integration complexity, output quality degradation, and unclear ownership, and none of the three is a model problem.", "audience": "VPs of Engineering, product and data leads.", "cta": "Name your pilot's real blocker. Get in touch.", "evidence": ["E17", "E16"], "why_this_slot": "Names the blockers the article argued, giving the reader a diagnostic they can run on their own stalled work."},
{"n": 12, "date": "2026-12-18", "format": "video feature", "territory": "N2", "job": "makes a CTO treat the EU AI Act watermarking obligation as a dated configuration task already past due.", "angle": "The EU AI Act machine-readable marking obligation took effect December 2, so for generative systems in the EU market the remediation is a concrete labeling task to schedule now.", "audience": "CTOs, heads of AI governance, legal-adjacent engineering leads in EU-facing orgs.", "cta": "Map your watermarking obligation now. Get in touch.", "evidence": ["E13", "E15", "E11"], "why_this_slot": "The deadline has passed, so the post lands as remediation fact in the confidence-gap arc, never as a countdown threat."},
{"n": 13, "date": "2026-12-22", "format": "case-study carousel", "territory": "N1", "job": "makes a CTO believe the control layer is something that gets built before go-live, because here is what building it looks like.", "angle": "An agent governed before launch has identity, data access, cost, and audit configured as securable objects, and that configuration is the deliverable, not a cleanup pass.", "audience": "CTOs, VPs of Engineering evaluating a governance partner.", "cta": "Stand up your control layer before launch. Get in touch.", "evidence": ["E46", "E44", "E9"], "why_this_slot": "The conversion week opens with proof that the control-layer thesis is deliverable work, not a slogan."},
{"n": 14, "date": "2026-12-23", "format": "explainer reel", "territory": "N2", "job": "makes a VP of Engineering see that human oversight becomes a rubber stamp when agents request 50 approvals a session.", "angle": "When users approve 50 or more agent actions per session, oversight stops being governance, so the control has to sit in configuration, not in the human clicking approve.", "audience": "VPs of Engineering, security and operations leads.", "cta": "Move oversight into configuration. Get in touch.", "evidence": ["E50", "E44"], "why_this_slot": "Sharpens why the control layer must be built, not performed, right before the final conversion posts."},
{"n": 15, "date": "2026-12-25", "format": "case-study carousel", "territory": "N4", "job": "makes a CTO ask for cost attribution by agent, team, and workload as a line item in the next build.", "angle": "An agent running autonomously for weeks with no chargeback is the interval on the cost line, and attribution by agent and workload is configurable before that bill arrives.", "audience": "CTOs, VPs of Data, FinOps leads.", "cta": "Put chargeback on every agent now. Get in touch.", "evidence": ["E26", "E27", "E57", "E23"], "why_this_slot": "The month closes by converting the cost territory into a proof-led ask, tying the board's cost line back to the interval it opened on."}]}
```
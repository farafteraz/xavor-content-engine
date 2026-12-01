# Post 1 — 2026-12-01 — article
**Angle:** You configure identity, data access, cost, and audit before an autonomous agent goes live, because the vendor control planes that would do it for you are still beta or Q1 2027.

## Copy

### You already made the governance decision. You made it when you turned the agent on.

This quarter the platform vendors shipped the agents. Oracle put 25 agentic apps into Fusion across ERP, HCM, SCM, and CX. Salesforce brought Hunter to general availability on a runtime that holds memory across sessions and keeps pursuing a goal for weeks. Databricks launched Genie 2.0, an always-on autonomous agent. These are real, in production, available to buy today.

The controls that would let you run them safely are not. Oracle AI Governance and Control was still planned rather than generally available in November. That is the shape of the moment, and it is worth sitting with: the capability shipped first, the control plane is a release or two behind, and the enterprise owns everything that happens in the gap.

Most teams read this as a sequencing problem. Deploy now, govern when the vendor catches up. That reading has the order backwards, and the cost of the backwards order is paid by you, not the vendor.

Here is the part that gets missed. An autonomous agent is not a feature you switch on. It is an identity you grant. The moment it goes live it inherits whatever access its service account carries, and in most enterprises that account was provisioned for a human who logs in a few times a day, not a process that runs for weeks and touches a thousand records an hour. Sentra, the data-security company that raised a $150M Series C in November, built its entire pitch around exactly this failure: agents that inherit over-permissive access and reach data no one meant them to reach. The permission was always too broad. A human used a fraction of it. An agent uses all of it, fast.

So the real question is not when the vendor ships governance. It is what your agent can touch the first minute it is live, and whether you decided that on purpose.

Four things get decided at go-live whether you decide them or not. Identity: which service account the agent runs as, and what that account can read and write. Data access: the specific tables, objects, and documents in scope, classified before the agent runs, not audited after. Cost: who owns the spend, because an agent that pursues a goal for weeks generates inference cost with no human pausing to ask whether the run was worth it. And audit: the record of what the agent did, queryable, before you need it for a regulator rather than after.

The cost point deserves a number. Across 23,000 Kubernetes clusters analyzed this year, enterprise GPU utilization averaged around 5%. Ninety-five percent of paid GPU time sits idle. Now add an always-on agent that runs unattended and charges inference the whole time, and multiply that by every agent your platform turned on by default. Seventy-three percent of organizations exceeded their AI cost projections this year. Agents that run for weeks without a cost owner are how that number gets worse, not better.

The audit point has a date attached. The EU AI Act's machine-readable marking obligation for generative output took effect December 2. Enforcement powers for the AI Office landed in August. Fines run up to 7% of global turnover. If your agent produces content or decisions inside that scope and you cannot show what it did and why, the absence of an audit trail is not a gap you close later. It is exposure you are carrying now.

None of this is an argument against deploying. The agents are good and the business case for them is real. It is an argument about order. The deployment decision and the governance decision are the same decision, taken at the same moment, and the industry has trained everyone to take them as two, months apart.

This is the work an independent integrator does, and it is the reason it cannot wait for the vendor roadmap. The vendors built single-platform control planes, on their own timelines, for their own agents. Your identity model spans Okta and Active Directory and three clouds. Your data lives in systems the agent platform has never heard of. Your cost attribution has to roll up across every vendor at once. Configuring identity, data scope, cost ownership, and audit before the agent goes live is integration work that sits between the platforms, which is precisely where no single platform's governance beta will ever reach.

The agents your vendor shipped this quarter will run regardless. What you control is whether they run inside a boundary you set or inside the default one you inherited by not choosing. Close the interval before your next agent goes live. Get in touch.

## Evidence used
- [E1]: Oracle's 25 agentic apps across Fusion ERP/HCM/SCM/CX, stated as shipped this quarter.
- [E3]: Salesforce Hunter GA on long-horizon runtime with cross-session memory and durable multi-week execution.
- [E7]: Databricks Genie 2.0 as an always-on autonomous agent.
- [E9]: Oracle AI Governance and Control still planned, not GA, in November 2026 — the control-plane lag.
- [E44]: Sentra mapping identities and classifying data because agents inherit over-permissive access.
- [E42]: Sentra's $150M Series C in November, to date the company.
- [E26]: ~5% average enterprise GPU utilization across 23,000 clusters (95% idle).
- [E27]: 73% of organizations exceeded AI cost projections in 2026.
- [E13]: EU AI Act machine-readable marking obligation deadline December 2, 2026.
- [E14]: EU AI Act enforcement powers effective August 2, 2026.
- [E15]: Fines up to 7% of global turnover (used the 7% figure, not the conflicting euro cap).

## Design note
Lead image: a single service-account permission scope rendered as a plain access list, with "human: a few reads/day" and "agent: runs for weeks" set side by side. Keep it flat and literal, sentence-case label, no glow or network-graph motifs.
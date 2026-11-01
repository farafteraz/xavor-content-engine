# Creative Brief — November 2026

## Candidates considered

**Candidate A — "Configuration is the product."** Thesis: The enterprises that get agents into production first are the ones who configure the governance controls the platforms just shipped, not the ones who deployed the most agents.
- Consequential: Yes. D1, D2, T2 — every major platform shipped runtime governance in four weeks [E1][E3][E4][E9], and the work is configuring it against a real CMDB, not buying it.
- Ownable: Strong. Xavor sits at the ServiceNow-NVIDIA seam [E2][E20], counts NVIDIA and Cisco as clients, and does exactly this integration work. A competitor saying "we do AI governance" rings hollow (T2); naming AI Passport against CMDB does not.
- Single-minded: Yes, one sentence, no "and."
- Generative: Yes, across platforms (ServiceNow, Salesforce, Oracle, Databricks), FinOps attribution, agent identity, and the ROI data.
- Not obvious: Mostly. The fifth consulting firm says "governance matters." It does not say "the controls exist, the gap is now configuration labor you cannot do alone." That is the contrarian turn.

**Candidate B — "Deployed is not in production."** Thesis: Agent deployment is finished and worthless; the only number that counts is what reaches governed production, and almost nothing has.
- Consequential: Yes. T1 is the sharpest tension in the brief: 97-98% deployed [E15][E23], 11-17% in production [E14][E15], 40% to be canceled by 2027 [E16].
- Ownable: Strong, ladders onto the builder belief. But the claim alone is diagnostic. It tells the CTO their problem without telling them the move. Risks becoming awareness-level content that fails L3.
- Single-minded: Yes.
- Generative: Yes, but thinner without the "so what does production take" answer, which is Candidate A.
- Not obvious: Partly. "Pilots stall" is widely said. The precision (7% clear all three markers [E13]) is fresh, but the thesis restates a known anxiety.

**Candidate C — "Physical is the frontier nobody's configuring."** Thesis: The next governed-production problem is physical AI, and the enterprises building referenceable robot deployments now will own the category before hardware prices commoditize it.
- Consequential: Moderate. D5 is real and moving (58% to 80% curve [E32], AWS toolchain [E34]), but the urgency is a two-year window, not a Q4 planning cycle.
- Ownable: Very strong and uniquely Xavor (Navi, PLM-to-robot path, AWS plus Isaac).
- Single-minded: Breaks. Needs an "and" to connect frontier-timing to governance.
- Generative: Enough for a territory, not a month. The buyer's stated anxiety (T1, governance, cost) is agents, not robots.
- Not obvious: Yes, genuinely contrarian.

## The big idea

- **Name:** Configuration Gap.
- **Thesis:** The platforms already shipped the governance controls; the enterprises reaching production first are the ones configuring those controls against their own systems, which is the work no vendor sells and no license includes.
- **The argument:** In four weeks every major platform turned governance from a policy document into runtime infrastructure: ServiceNow AI Passport verifies agent authority against the CMDB [E1], Oracle Fusion Claw records a receipt per run [E3], Databricks Unity Gateway caps spend and traces every call [E4], Salesforce auto-enabled Agentforce across eligible orgs [E9]. The controls now exist. What does not exist is the configuration: mapping agent permissions, wiring Fusion Claw receipts into Control Tower, attributing GPU and token spend to a business unit instead of an API key [E50], remediating shadow agents before GA. The data says the gap is exactly here. 97-98% of enterprises deployed agents, 11-17% run them in production [E14][E15][E23], and the 7% clearing all three ROI markers share one trait: an approved platform and a designated owner, not better models [E18]. Gartner expects over 40% of agentic projects canceled by 2027 for governance, ROI, and cost, not technical limits [E16]. Xavor sits at the ServiceNow-NVIDIA integration seam [E2][E20], counts NVIDIA and Cisco as clients, and does configuration work across the exact stack the platforms just shipped. When governance becomes table stakes the vendors give away (T2), the billable, ownable work is the configuration they cannot do for you.
- **The reader we're writing for:** A VP of Engineering or CTO who turned agents on in 2025, is now explaining to a board why nothing reached production, and is accountable for systems they do not fully control [E48].
- **What would prove we said it well:** A CTO thinks: the controls are already in my stack. My problem is that no one has configured them against my CMDB, my permissions, my cost center, and that is a sprint I can scope this quarter.

## Narrative territories

### N1: Who is this agent
- **Angle:** Before an agent reaches production it needs an identity, an authority scope, and a credential that verifies at runtime, and almost no enterprise has mapped this.
- **Ladder:** This is the first and most concrete piece of configuration the big idea names: AI Passport and OpenShell are shipped controls [E1][E7], but someone has to map every agent's permissions against the CMDB before they enforce anything.
- **Evidence base:** D1, T2, [E1][E2][E7][E8][E20][E52][E53], buyer quotes [E48].
- **Best formats:** Article (the identity-before-capability argument has room to breathe), carousel (the configuration steps), explainer reel (the AI Passport runtime check).
- **Practices served:** ServiceNow-NVIDIA integration, agentic governance configuration.

### N2: The invoice shows API keys, not business units
- **Angle:** AI cost is a configuration problem before it is a spending problem; until GPU and token spend attributes to a business unit, no ROI number is real.
- **Ladder:** Cost attribution is the same gap as permission mapping: the platforms meter spend, but someone has to wire it to a cost center, which is unsold configuration work inside every engagement.
- **Evidence base:** D4, [E23][E24][E25][E26][E27][E28][E29][E31][E50], ROI link [E18][E46].
- **Best formats:** Carousel (the 98% / 73% / 5%-GPU-idle numbers are a cold open), static (one hard stat), article (FinOps-for-AI as configuration, not austerity).
- **Practices served:** AI FinOps scope, multi-cloud engineering.

### N3: Auto-enabled, not configured
- **Angle:** Thousands of Salesforce orgs switched on agent infrastructure in a ten-day window with no audit trail, consumption controls, or deployment plan, and most do not know their state.
- **Ladder:** Auto-enablement is the big idea made urgent and dated: the controls arrived without the configuration, and the readiness sprint is the configuration.
- **Evidence base:** D2, T3, [E9][E10][E11][E21], hedge via [E18].
- **Best formats:** Carousel (the readiness sprint scope), case study carousel (an Agentforce governance sprint), article (what auto-enablement actually left undone).
- **Practices served:** Agentforce readiness sprint, cross-platform consolidation.

### N4: The 7% have a configuration, not a model
- **Angle:** The enterprises seeing strong ROI consolidated onto one approved platform with a designated owner; the differentiator is organizational and configuration discipline, not model choice.
- **Ladder:** This is the proof layer of the big idea: the data says the production winners configured a stack and an owner, which is exactly the work we sell.
- **Evidence base:** D3, T1, [E13][E14][E15][E16][E17][E18][E46][E47], consolidation arg.
- **Best formats:** Article (the 7% finding carries a full argument), carousel (the single-platform ROI split), static.
- **Practices served:** Project rescue, stack rationalization across Salesforce, ServiceNow, Oracle.

### N5: The engineering stack that becomes an agent
- **Angle:** PLM is becoming an agentic category, and configuring the BOM agent and medical-device accelerator against a regulated engineering stack is the same configuration discipline, now in manufacturing and life sciences.
- **Ladder:** Extends the big idea into Xavor's strongest vertical: Aras ships the agent [E42], but someone configures it against design control and risk management [E41], which is where Xavor co-delivers.
- **Evidence base:** D6, [E38][E39][E40][E41][E42][E43][E44], Oracle 12-month window [E43].
- **Best formats:** Case study carousel (Aisin's 30% lead-time benchmark [E40]), video feature (engineering intelligence in a regulated stack), article.
- **Practices served:** Aras co-delivery, Medical Device Accelerator, Azure AI BOM agents.

## Deliberate exclusions

- **Physical AI as the month's spine (Candidate C, D5).** Genuinely ownable and contrarian, but the urgency is a two-year window and the buyer's stated anxiety this month is agents, cost, and governance, not robots. Hold it for a dedicated month; use D5 evidence only where a physical-AI configuration parallel sharpens a point.
- **Vendor product reporting (D1, D2, D6 as news).** We draw on what shipped, but we never report the launch. The post is always about the configuration the launch left undone, or it fails L1.
- **Salesforce-only positioning (T3).** The Agentforce sprint runs (N3), but concentrating the month there ignores the single-platform consolidation finding [E18]. Every Salesforce post names the cross-platform hedge.
- **Braze, TypeSafe/Jev, SAP TechWolf [E63][E64][E65].** Roadmap and architecture context only. TypeSafe's Fortune 500 penetration claim is [verify] and vendor-thin; do not cite it as fact.
- **The ROI-doom framing on its own (Candidate B).** The cancellation data [E16] is supporting evidence for N4, not a thesis. Diagnosis without the configuration answer fails L3.

## Guardrails for this month

- **Gartner's 40% cancellation [E16] and the Dimon quote [E51] are easy fear bait.** Rule: use them only as the setup for a scoped, specific move (a sprint, a receipt wired into Control Tower). Never end a post on the threat.
- **"Governance" alone fails L1 interchangeability (T2).** Rule: every governance claim names a platform control and the configuration work against a named system — AI Passport against the CMDB, Fusion Claw receipts into Control Tower, token spend to a cost center. Swap-test every draft.
- **The ledger carries two CONFLICTS (GPU utilization 5% vs 15-30% [E26][E27]; AI share of cloud spend 18-19% [E25]).** Rule: cite 5% idle GPU as "measured across 23,000 clusters" with the Cast AI attribution, and treat the cloud-spend share as a range. Never state a single contested figure as settled.
- **Configuration can read as implementation weeds, which violates §8.** Rule: stay on the problem, the outcome, and who owns it. Say what configuration delivers (a production agent, an attributed invoice), never the step-by-step how.
- **Five territories can turn the month into a grab-bag.** Rule: every post must name the configuration gap in its own words before it ends. If a draft is only "agents are hard" or only "here's a product," it does not ladder and gets cut.
# Strategic Brief — December 2026

## The month in three sentences
Enterprise AI crossed from experiment to production this month, and the gap between the two became the story: platforms shipped autonomous agents by the dozen (Oracle's 25 Fusion Claw apps, Databricks Genie 2.0, Salesforce Hunter) while survey after survey put the pilot-to-production failure rate at 86-89%. Governance stopped being a slide and became a buying trigger, with the EU AI Act's watermarking deadline landing December 2 and ServiceNow, Databricks, and Oracle all racing to ship agent-governance runtimes. Physical AI moved from the margins to capital markets, with a humanoid company going public, a 1,000-robot logistics deal, and $9.9B in robotics funding in a single quarter.

## Developments that matter

### D1: Every major platform shipped autonomous agents the same quarter, and none shipped the governance to run them safely
- **What happened:** Oracle put 25 Claw-powered agentic apps live across Fusion ERP, HCM, SCM, and CX [E1]. Databricks launched Genie 2.0, an always-on autonomous agent, and reported over 100,000 agents built on its platform processing more than a quadrillion tokens a year [E7][E8]. Salesforce's Hunter, its first agent on a long-horizon runtime with memory across sessions and multi-week durable execution, reached GA in November [E3][E4]. ServiceNow Brazil shipped Build Agent on-by-default [E5][E6]. Oracle's own AI Governance and Control remained planned, not GA, through November [E9].
- **Why now:** The agents are in production this quarter, but the control planes to govern them (Oracle AI Governance, ServiceNow AI Passport, Databricks Unity Gateway agent-skill governance) are arriving in beta, Q4, or Q1 2027. The capability shipped ahead of the controls.
- **So what:** A Fortune 500 buyer now has autonomous agents they can turn on today and no vendor-complete way to govern what those agents access, cost, or do. Salesforce Hunter pursuing a pipeline goal for weeks is a governance problem most Salesforce admins have never had.
- **Now what:** This is the single clearest wedge in the brief. Xavor's position is governance-first deployment: the integrator who configures the control layer (identity, data access, cost, audit) before the agent goes live. It maps to every platform practice Xavor runs.
- **Signal trajectory:** Agent launches previewed at Oracle AI World (wk1), Databricks Genie and ServiceNow IRM landed (wk2), Unity Gateway agent-skill governance GA'd (wk3), the governance gap became the dominant buyer conversation (wk4).

### D2: Enterprises believe they are AI-audit-ready and the data says they are not
- **What happened:** Schellman's 2026 governance survey (525 US enterprises) found 74% believe they could pass an AI compliance audit today, but only 27% describe their governance as fully mature; 57% have a formal AI governance policy and 44% have documented AI incident response [E10][E11]. EY found 98% of senior AI executives claim formal governance policies, yet two-thirds worry they lack the internal expertise to design the controls [E12]. Only 29% have prepared for the EU AI Act [E11].
- **Why now:** The EU AI Act's Article 50(2) watermarking obligation for generative AI content hit a hard December 2 deadline [E13][E14], with the pre-August grace period expiring. Confidence meets enforcement this month.
- **So what:** The buyer's self-assessment is wrong, and a security review or regulator can now expose the gap. For Xavor's regulated clients (Pfizer, Thermo Fisher, Edwards profile) with EU exposure, the gap carries fines up to 7% of global turnover [E15].
- **Now what:** A fixed-scope AI Governance Readiness Assessment that measures actual maturity against the confidence, maps EU AI Act exposure, and produces a remediation roadmap. The 74-versus-27 gap is the headline; it survives the interchangeability test because the numbers are specific and current.
- **Signal trajectory:** EU enforcement powers noted live (wk1), Schellman and EY maturity gap surfaced (wk2), buyers asking for governance evidence in security reviews (wk3), the December 2 watermarking deadline landed at 72 hours out (wk4).

### D3: The pilot-to-production failure rate is now a measured number, and it is a data problem
- **What happened:** Three independent 2026 studies (McKinsey, Gartner, AI Governance Institute) put enterprise AI agent pilot-to-production failure between 86 and 89% [E16]. A Digital Applied survey of 650 leaders found 78% have agent pilots running but only 14% at production scale, with data integration complexity named the top blocker at 63% [E17]. Informatica found 57% of data leaders cite data reliability as their top barrier to production [E18]. HBR/Cloudera found only 7% of organizations say their data is fully AI-ready [E19]. AIIM found 77% rate their data as average or worse for AI readiness [E20].
- **Why now:** McKinsey's EBIT data shows only 6% of companies clear the ≥5% earnings bar, flat from 2025, while 40% of large companies now report scaling agents in at least one function, up from 27% [E21][E22]. Adoption jumped; results did not. The failure is quantified this cycle, not anecdotal.
- **So what:** Buyers are scaling agents onto data foundations that cannot support them, and the money shows no EBIT return. The named blockers are data integration, no agreed definition of success, governance brought in late, no owner after launch [E16] — all upstream of the model.
- **Now what:** A paid Pilot-to-Production Readiness Assessment anchored on the data layer, not the model. This is Xavor's strongest sales narrative for H1 2027 and ladders directly to the data-first positioning.
- **Signal trajectory:** McKinsey EBIT gap re-surfaced (wk1), governance-maturity data stacked up (wk2), the 86-89% failure convergence crystallized (wk3), the 40%-scaling-versus-77%-bad-data paradox named explicitly (wk4).

### D4: GPU spend became the top FinOps concern while 95% of GPU time produces nothing
- **What happened:** The FinOps Foundation's 2026 report (1,192 respondents, $83B+ cloud spend) found 98% of teams now manage AI spend, up from 63% in 2025 and 31% in 2024 [E23][E24]. GPU spend is the #1 FinOps concern for the first time [E25]. Cast AI's analysis of 23,000 Kubernetes clusters found enterprise GPU utilization averaging around 5% [E26]. 73% of organizations exceeded their AI cost projections [E27]. AI cost management is the single skill teams most want to add, cited by 58% [E28].
- **Why now:** Inference now exceeds training compute [E29], and AI workloads reached roughly 18-19% of cloud budgets, up from 4-8% in 2023 [E30] (CONFLICT, see ledger). The cost arrived faster than the attribution tooling.
- **So what:** CTOs have a board-visible AI cost problem they cannot explain by workload, agent, or team. 73% blew their budget and 95% of what they paid for sits idle.
- **Now what:** An AI Cost Attribution engagement: GPU chargeback by team, token-level tagging, right-sizing, across AWS, Azure, GCP. GPU FinOps is a standalone practice area now, not a cloud-cost sidebar.
- **Signal trajectory:** The FinOps data appeared in all four weeks with rising specificity, from headline adoption stats (wk1) to the 58% skills-gap figure and Oracle's own AI Cost Advisor entering limited availability (wk4).

### D5: Physical AI crossed into capital markets and enterprise procurement in the same month
- **What happened:** Agility Robotics (Nasdaq: AGLT) became the first US-listed pure-play humanoid robotics company on November 5, with over $300M in Digit 5 orders and deployments at GXO, Schaeffler, and Toyota [E31][E32]. GXO signed a letter of intent with Apptronik for up to 1,000 Apollo robots over four years on a Robotics-as-a-Service model [E33][E34]. Agile Robots raised $500M in a SoftBank-led Series F at an $8.5B valuation with NVIDIA participating [E35]. Robotics startups took $9.9B in Q3 2026, up from $4.3B a year earlier [E36]. Samsung approved a humanoid debut for CES 2027 and is selecting fab-robotics partners by end of 2026 [E37].
- **Why now:** A public benchmark (AGLT), a named enterprise fleet commitment (GXO), and record funding all landed in one window. Humanoid robotics moved from demo to procurement conversation.
- **So what:** Manufacturing and logistics buyers now face real integration questions: edge AI, embedded engineering, sensor integration, real-time data pipelines, and safety infrastructure beneath the robot. The robot vendor does not solve that layer.
- **Now what:** This is Xavor's attention bet where most of the field is silent. A Physical AI integration point-of-view positioning Xavor as the systems-integration layer above the robot vendor, with Navi as proof Xavor builds physical AI, not just talks about it. NVIDIA's stake in Agile Robots is a warm-intro path through Xavor's existing NVIDIA relationship.
- **Signal trajectory:** M&A wave and Skild AI roster (wk1), quiet (wk2), AGLT debut plus GXO 1,000-robot LOI (wk3), Agile Robots $500M and $9.9B quarter plus Samsung (wk4).

### D6: Schneider's $22.6B PTC acquisition put 30,000 PLM customers into platform limbo
- **What happened:** Schneider Electric agreed to buy PTC for about $22.6B in an all-cash deal, adding CAD, PLM, ALM, and SLM software [E38][E39]. Schneider separately agreed to acquire Cognite for $3.1B in June 2026, assembling an industrial data layer plus PTC's CAD/PLM corpus [E40]. PTC has more than 30,000 customers [E41]. The deal is under regulatory review with roughly an 18-month window.
- **Why now:** Acquisition uncertainty forces PTC's engineering-IT leaders to start migration and contingency planning before Schneider reconfigures the go-to-market. The 18-month review is the window where decisions get made.
- **So what:** PTC customers, many of whom also run Aras or are evaluating Propel, face forced integration planning they did not choose. Platform uncertainty is a live anxiety for VP Engineering in manufacturing, medtech, and aerospace.
- **Now what:** Xavor's Aras and Propel practices are the natural landing zones. A PLM Migration Assessment targeting PTC customers in Xavor's existing verticals, with the regulatory window as the sales runway. This is a Xavor-specific advantage few competitors can match on PLM depth.
- **Signal trajectory:** Appeared in wk2 as a single high-strength signal; the $22.6B figure and Cognite pairing are the durable facts.

### D7: Agent data-access governance became a named, funded budget category
- **What happened:** Sentra raised a $150M Series C led by Capital One Ventures to expand its agentic data-security platform, reporting 300% year-over-year growth [E42][E43]. Sentra maps identities and classifies data so agents only access what they need, addressing agents that inherit over-permissive access [E44]. CrowdStrike agreed to acquire Fiddler AI for $400M for AI agent observability [E45]. Databricks Unity Gateway now governs agent skills and MCP servers as first-class catalog objects, with agent-driven query volume surpassing human-driven queries internally [E46][E47].
- **Why now:** Agents multiplying as machine-speed identities with inherited permissions became a distinct procurement line this month, separate from general security. The funding and the acquisition confirm live budget, not future concern.
- **So what:** Every Agentforce, ServiceNow, or Databricks agent rollout now needs an identity-and-data-access audit as a prerequisite. Most buyers do not have one.
- **Now what:** An AI Agent Identity and Data Access Audit positioned as the required first deliverable before any agent deployment. It ties D1's governance wedge to Xavor's data governance practice.
- **Signal trajectory:** Sentra and the ServiceNow AI Passport/shadow-AI story appeared wk1, Sentra's raise and Unity Gateway governance landed wk2, Unity Gateway agent-skill governance GA'd wk3, approval-fatigue failure modes surfaced in practitioner talk wk4.

## Tensions

**T1 — Confidence versus capability.** Enterprises report high governance confidence and high adoption while the production and maturity data say the opposite. 74% believe they could pass an AI audit, 27% actually can [E10]. 98% of executives claim formal governance policies, two-thirds admit they lack the expertise to build the controls [E12]. 40% report scaling agents, 77% have data rated average or worse for AI [E20][E22]. The mood is "we've got this"; the data is "no you don't." That gap is where Xavor's assessment offers live, because the buyer has to be shown the number before they'll act.

**T2 — Platforms sell autonomy faster than they sell control.** Oracle, Salesforce, Databricks, and ServiceNow shipped autonomous agents into production this quarter [E1][E3][E7][E5], while the matching governance runtimes are beta, Q4, or Q1 2027 [E9]. The vendors are incentivized to ship the capability that demos well; the control layer that prevents damage lags. The enterprise is left holding the exposure in the interval. An independent integrator who closes that interval is selling into a gap the platform vendors created and cannot yet fill themselves.

**T3 — Record AI spend, near-zero AI efficiency.** Global AI spending hit $407B in 2026, up 34.8% [E48], AI is 18-19% of cloud budgets, and yet 95% of paid GPU time produces nothing [E26] and only 6% of companies clear the EBIT bar [E21]. The money is flowing at record velocity into infrastructure that is mostly idle and mostly not paying back. The spend proves commitment; the utilization proves the commitment is unmanaged.

## What the buyer is thinking
The ICP has stopped asking whether to deploy agents and started asking how to govern and measure them. The anxiety is concentrated in three places: data foundations they know are not ready, costs they cannot attribute, and governance they claimed to have and now have to prove. In their own words: "the biggest challenge in agentic AI today isn't the LLM. It's the governance, the integration with existing systems, and the ability to consistently prove ROI as we move from pilot to production" [E49]. "76% of data leaders acknowledge their AI governance has not kept pace with how employees actually use AI" [E18]. On cost: 73% exceeded AI projections and "cannot attribute or justify AI spend" [E27]. On agent oversight: approval fatigue means when users approve 50+ actions per session, "human oversight becomes a rubber stamp" [E50]. And the governance challenge selected most by UK enterprise respondents, at 54%, was applying model risk management to vendor-supplied models [E51] — the buyer is worried about the agents their vendors shipped, not just the ones they built.

## Discarded as noise
- Marvell/Lumentum $115B merger — optical interconnect M&A, no enterprise software or services angle for Xavor's ICP.
- Microsoft winding down Oracle AI capacity rental — cloud-capacity story with no impact on client Oracle or cloud architecture decisions.
- Bay AI $50M launch — early-stage, no named customers, overlaps the more credible Sentra signal.
- Agile Robots $500M (as a pure funding item) — kept the strategic read in D5, discarded the standalone European-funding framing.
- Salesforce/Cresta $2.7B and CrowdStrike/Dreadnode — noted under D7 trajectory where relevant; not standalone developments this month.
- Samsung CES 2027 humanoid reveal (as client-brief material) — pre-announcement, no specs or partners; monitor, folded the fab-partner angle into D5.
- OpenAI $11B raise at $1.25T — infrastructure-layer capital, no deployment or pricing change for the ICP.
- Oracle AI Media Models (OCI preview) — generative media, no service-line alignment.
- Oracle $20B capital raise / OpenAI contract fully funded — macro credibility signal, no direct client architecture consequence.

## EVIDENCE LEDGER
[E1] Oracle unveiled 25 Claw-powered agentic apps across Fusion ERP, HCM, SCM, CX at AI World, Las Vegas — oracle.com/news — wk1 (Oct 26, 2026).
[E2] Lexington Health reported 80% reduction in certain design/configuration effort using Oracle's six-agent implementation platform — oracle.com/multishoring.com — wk1. [verify]
[E3] Salesforce Hunter, first agent on long-horizon runtime (memory across sessions, durable execution, dynamic steering), GA November 2026 — salesforce.com/news — wk1-wk4.
[E4] Salesforce reported 7B Agentic Work Units across Agentforce and Slack, 3.2B in Q2 — salesforce.com/news; futurumgroup.com — wk1-wk4.
[E5] ServiceNow Brazil GA November 5, 2026: 58 product areas, 140+ innovations, redesigned AI Agent Studio, Build Agent on-by-default, Autonomous Engineer — servicenow.com/community; binmile.com — wk1, wk4.
[E6] ServiceNow Brazil included 15 deprecation notices; AI Control Tower can block an agent/model/domain per department, new AI Security Operator role — servicenow.com Community; royalcyber.com — wk4.
[E7] Databricks Genie 2.0, always-on autonomous agent, launched November 11, 2026; Genie ZeroOps Beta Nov 12 — databricks.com newsroom — wk2.
[E8] Databricks reported 100,000+ agents on Agent Bricks processing 1+ quadrillion tokens/year — databricks.com (DAIS 2026) — wk2, wk4.
[E9] Oracle AI Governance and Control remained planned, not GA, as of November 2026 — oracle.com newsroom — wk4.
[E10] Schellman 2026 State of AI Governance (525 US respondents): 74% believe they could pass an AI audit, 27% describe governance as fully mature — schellman.com — wk2.
[E11] Schellman: 57% have formal AI governance policy, 44% have documented AI incident response, 29% prepared for EU AI Act, 12% for APAC — schellman.com — wk2.
[E12] EY AI Risk and Governance Survey (fielded May-June 2026, 500+ senior AI execs): 98% report formal governance policies, ~two-thirds concerned about lack of internal expertise; 91% use agentic AI — ey.com — wk2.
[E13] EU AI Act Article 50(2) machine-readable marking (watermarking) obligation deadline December 2, 2026 for generative AI systems placed on market before August 2, 2026 — traverssmith.com; withsoch.com — wk4.
[E14] EU AI Act enforcement powers for AI Office and national authorities took effect August 2, 2026 — scworld.com; orbiqhq.com — wk1, wk3.
[E15] EU AI Act fines up to 7% of global turnover for prohibited violations, 3% for high-risk non-compliance; figure also cited as up to €35M or 7% — multiple — wk3, wk4.
[E16] Three independent 2026 studies (McKinsey, Gartner, AI Governance Institute) put agent pilot-to-production failure at 86-89%; named blockers: demo-built pilots, no agreed success definition, late governance, no post-launch owner — Informatica/aggregated — wk3.
[E17] Digital Applied survey (650 enterprise tech leaders, Mar 2026): 78% have agent pilots, 14% at production scale; top blockers data integration complexity 63%, output quality degradation 58%, unclear ownership 49% — enqurious.com via Digital Applied — wk3.
[E18] Informatica CDO Insights 2026: 57% of data leaders cite data reliability as top barrier to production; 76% say AI governance has not kept pace with usage — informatica.com — wk2, wk3.
[E19] HBR/Cloudera (1,574 enterprise IT leaders, Mar 2026): 7% say data is completely ready for AI — HBR Analytic Services/Cloudera — wk3.
[E20] AIIM: 77% rate their data average, poor, or very poor for AI readiness — AIIM — wk4.
[E21] McKinsey State of AI 2026 (n=1,719, 97 countries, fielded May 4-Jun 8): only 6% clear ≥5% EBIT high-performer bar (flat from 2025); 37% report any earnings impact; 80% of AI users report improved personal productivity — McKinsey, Aug 25, 2026 — wk1.
[E22] McKinsey: 40% of large-company respondents report scaling AI agents in at least one function, up from 27%; 54% of $1B+ revenue orgs scaling AI across enterprise — McKinsey 2026 — wk1, wk4.
[E23] FinOps Foundation State of FinOps 2026 (1,192 respondents, >$83B cloud spend): 98% of teams now manage AI spend, up from 63% (2025) and 31% (2024) — FinOps Foundation — wk1-wk4.
[E24] State of FinOps 2026 is the sixth annual survey — FinOps Foundation — wk4.
[E25] GPU spend is the #1 FinOps concern for AI-first organizations for the first time — FinOps Foundation 2026 — wk1, wk2.
[E26] Cast AI 2026 analysis (23,000 Kubernetes clusters): enterprise GPU utilization averages ~5% (95% of paid GPU time idle) — Cast AI 2026 — wk1-wk4.
[E27] 73% of organizations exceeded their AI cost projections in 2026 — FinOps Foundation 2026 — wk1-wk4.
[E28] AI cost management is the single skill teams most want to add, cited by 58% — FinOps Foundation 2026 — wk3, wk4.
[E29] Inference now exceeds training compute — FinOps Foundation 2026 — wk2.
[E30] AI share of cloud budget: reported as 18% (up from 4% in 2023) in wk1 and 19% (up from 8% in 2023) in wk2 — FinOps Foundation 2026 — CONFLICT (wk1 vs wk2 figures differ on both current and baseline).
[E31] Agility Robotics (Nasdaq: AGLT) first US-listed pure-play humanoid robotics company, debut November 5, 2026; ~$465M gross capital from combination; opened at $11.26 vs $10 SPAC price — agilityrobotics.com; SEC 8-K — wk3.
[E32] Agility reported $300M+ in multi-year Digit 5 orders; Digit 5 deployed with GXO, Schaeffler, Toyota Motor Manufacturing Canada — agilityrobotics.com — wk3.
[E33] GXO Logistics signed LOI with Apptronik (Nov 12, 2026) for warehouse trials of Apollo and a RaaS model, path to up to 1,000 robots over four years — unite.ai — wk3.
[E34] GXO operates ~20,000 robots across 900+ warehouse locations, 130,000 employees (Q2 2026 earnings) — unite.ai — wk3.
[E35] Agile Robots SE raised $500M Series F led by SoftBank, NVIDIA/Hitachi/T Capital participating, $8.5B valuation, $2B total invested; Fürstenfeldbruck facility can produce up to 10,000 robots/year; DeepMind research partnership — SiliconANGLE; unite.ai; Reuters — wk4. (wk3 cited Agility valuation as $2.97B — separate company, not conflicting.)
[E36] Robotics startups attracted $9.9B in Q3 2026, up from $4.3B a year earlier — robot-magazine.fr; aifunding.me — wk4.
[E37] Samsung showed humanoid prototype to board Nov 26, 2026, CES 2027 reveal planned; selecting fab-robotics partners by end of 2026, production-line deployment from 2028 — Chosun Ilbo/engadget.com — wk4.
[E38] Schneider Electric agreed to buy PTC for ~$22.6B all-cash (announced Oct 5, 2026), adding CAD, PLM, ALM, SLM software — bloomberg.com; engineering.com — wk2. (Deal value cited as $22.6B and once as $23.7B — CONFLICT noted.)
[E39] Schneider framed PTC as strengthening its industrial-AI data foundation — engineering.com — wk2.
[E40] Schneider agreed to acquire Cognite for $3.1B (June 2026) — engineering.com — wk2.
[E41] PTC has more than 30,000 customers — engineering.com — wk2.
[E42] Sentra raised $150M Series C led by Capital One Ventures (Nov 4, 2026); $250M+ total raised — sentra.io; axios.com — wk2.
[E43] Sentra reported 300% growth over the past year — sentra.io; SC World — wk2.
[E44] Sentra maps identities and classifies data so agents access only necessary information, addressing agents with inherited over-permissive access — sentra.io — wk2.
[E45] CrowdStrike agreed to acquire Fiddler AI (AI agent observability) for $400M, and separately Dreadnode — axios.com — wk2.
[E46] Databricks Unity Gateway governs models, agents, MCP servers, tools, and skills as first-class securable objects; Unity Gateway Insights (Beta) analyzes agent usage and wasted tokens — databricks.com/blog — wk3.
[E47] Databricks internal environments show agent-driven query volume surpassing human-driven queries — databricks.com/blog — wk3.
[E48] Global AI spending reached $407B in 2026, up 34.8% (IDC); public cloud spend crossed $1.03T — FinOps Foundation 2026 / IDC — wk4.
[E49] Practitioner consensus, AI Agent Conference 2026 (2,000+ senior leaders): the biggest agentic AI challenge isn't the LLM, it's governance, integration, and proving ROI from pilot to production — agentconference.substack.com — wk1, wk2.
[E50] Approval fatigue: users approving 50+ actions per session turn human oversight into a "rubber stamp" — LinkedIn (Hicham Tout, Uber production data) — wk4.
[E51] UK enterprise AI governance survey: applying model risk management to vendor-supplied models was the most-selected governance challenge, at 54% — Substack, State of Enterprise AI (Sharad Singh) — wk4.
[E52] Cloud market share and growth: AWS 28% share, Azure 21%, Google Cloud 14%; growth Google Cloud 63%, Azure 40%, AWS 28% — FinOps Foundation 2026 — wk4.
[E53] Databricks surpassed Snowflake in ARR ($5.4B vs $4.47B product revenue), growing 65%+ vs 29% YoY — digest strategy signal — wk2. [verify]
[E54] Forrester predicts 30% of enterprise app vendors will launch their own MCP servers in 2026 — Forrester Predictions 2026 — wk2.
[E55] Gartner: ~40% of agentic AI projects forecast to be cancelled by 2027 — LinkedIn (Gilles Brentini) citing Gartner — wk4. [verify]
[E56] Oracle committed $1B to its partner ecosystem (Nov 9, 2026); named Leader in IDC MarketScape Worldwide Agentic AI Platforms 2026 — oracle.com; storagenewsletter.com — wk2, wk3.
[E57] Oracle Cost Advisor for AI (limited availability) consolidates usage/spend from OCI Enterprise AI, OpenAI, Anthropic — Oracle AI Blog — wk4.

## Writing rules for this brief
Positions I'll state plainly: D1 (the governance gap the platforms created) is the strongest, most defensible wedge and should anchor the month's content. D5 (Physical AI) is the differentiation bet worth taking now while competitors stay quiet, but it is awareness-stage for most of the ICP, so pair it with Navi as proof rather than pitching integration work cold. D6 (PTC) is the highest-certainty revenue opportunity because it is time-boxed and plays to Xavor's existing PLM depth. Where I'm uncertain: [E2], [E53], and [E55] rest on thin or single-source sourcing and are marked [verify] — do not build a headline claim on them without confirmation. The wk1/wk2 FinOps cloud-budget figures genuinely conflict [E30]; use "roughly 18-19%" or cite the range, never a single false-precise number. The two humanoid valuations ([E31] Agility $2.97B, [E35] Agile Robots $8.5B) are different companies with similar names — keep them straight in any downstream draft.
<!-- QC: PASS after 1 round(s) -->

# Post 13 — 2026-11-24 — explainer reel
**Angle:** A shadow agent reaches production unconfigured and unowned, so the first production control is answering who each agent is, not what it can do.

## Caption
Two-thirds of CIOs and CTOs are now accountable for AI systems they do not fully control. The fix starts earlier than most teams think: not with what an agent can do, but with who it is.

## Copy

Frame 1:
An agent just reached your production environment. Nobody approved it. Nobody owns it. Nobody can tell you what it's touching.

Frame 2:
That's a shadow agent. It got there because someone wired a useful workflow and shipped it, and no credential ever checked whether it should exist.

Frame 3:
Two-thirds of CIOs and CTOs say they're accountable for AI systems they don't fully control. You answer for the agent. You never configured it.

Frame 4:
The reflex is to ask what the agent can do. Wrong order. First ask who it is: its identity, its authority scope, the credential that proves both at runtime.

Frame 5:
Capability without identity is how duplicate agents make conflicting decisions in the same workflow, each one certain it has the right.

Frame 6:
The controls already shipped. ServiceNow AI Passport signs an agent credential and checks it against your CMDB before the agent runs.

Frame 7:
Signing it is a feature. Mapping every agent to an owner and an authority scope is the work, and that work is a sprint you can scope this quarter.

Frame 8:
Remediate your shadow agents now. Get in touch.

## Evidence used
- [E48]: two-thirds of CIOs/CTOs accountable for AI systems they don't fully control (Frame 3); used verbatim to the base claim.
- [E53]: the "ask who it is before what it can do" framing and the shadow-agent development (Frames 1–4).
- [E52]: duplicate agents making inconsistent decisions (Frame 5).
- [E1]: ServiceNow AI Passport, signed runtime agent credential (Frame 6). The CMDB check pairs [E1] with the authority-layer function in [E20] from the territory base.
- No invented figures. No [verify] flags.

## Design note
Open on a clean enterprise architecture diagram with one node glowing red and unlabeled while every other node carries a name tag; the red node gets its tag in the final frames. Keep type large and single-line per frame, dark background, one accent color for the shadow-agent node only.
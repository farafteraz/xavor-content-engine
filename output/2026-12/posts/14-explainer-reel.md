<!-- QC: PASS after 3 round(s) -->

# Post 14 — 2026-12-23 — explainer reel
**Angle:** When users approve 50 or more agent actions per session, oversight stops being governance, so the control has to sit in configuration, not in the human clicking approve.

## Caption
By the fiftieth approval request in a session, the reviewer is clicking yes on reflex. The answer is to shrink what the agent can ask for, so most of those prompts never reach a human.

## Copy

Frame 1:
Your agent asked a human to approve 50 actions this session. By action nine, nobody was reading.

Frame 2:
Uber's production data calls this approval fatigue. Past a point, every click is a yes. [E50]

Frame 3:
You can't review at machine speed. Each unread approval slows the agent without governing it.

Frame 4:
So the control moves earlier, into what the agent is permitted to reach before it runs, where a decision made once holds for every session after.

Frame 5:
Sentra maps identities and classifies data so an agent touches only what the task needs. Fewer requests, fewer rubber stamps. [E44]

Frame 6:
Agents inherit over-permissive access by default, and until you narrow it the prompts keep coming, one approval at a time, faster than anyone can read them. [E44]

Frame 7:
Access limits you configure hold at any speed the agent runs. They scale with the agent, not with the person clicking approve.

Frame 8:
Move oversight into configuration. Get in touch.

## Evidence used
- [E50]: the 50-actions-per-session approval-fatigue finding (Uber production data), framing the opening and naming the mechanism in frames 1 and 2.
- [E44]: Sentra's identity mapping and data classification that narrows what an agent can access; inherited over-permissive access as the condition the configuration fixes, across frames 5 and 6.

## Design note
Keep it plain and legible: dark background, one line of text per frame in a clean sans, with a small running approval counter in a corner that climbs from 9 to 50 across the first three frames, then disappears once the message shifts to configuration. No robot or shield icons.
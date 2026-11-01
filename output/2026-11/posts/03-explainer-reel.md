<!-- QC: PASS after 2 round(s) -->

# Post 3 — 2026-11-05 — explainer reel
**Angle:** A signed agent credential only enforces anything once its permissions are mapped against the live CMDB, which is the step the platform leaves to you.

## Caption
ServiceNow's AI Passport signs a runtime credential for every agent. The signature proves identity. Whether the agent can touch a given system depends entirely on how you configured it against your CMDB, and that part ships empty.

## Copy

Frame 1:
An agent requests access to a production system. ServiceNow AI Passport checks it at runtime before anything runs.

Frame 2:
The passport is a cryptographically signed credential, launched October 15 with NVIDIA as design partner. It answers one question: who is this agent.

Frame 3:
It verifies the signature holds and the credential hasn't been revoked. Identity, confirmed in milliseconds.

Frame 4:
Then it checks authority against your CMDB. Is this agent permitted to touch this database, this change record, this customer object.

Frame 5:
That answer comes from your configuration. The passport reads the permissions; it does not define them. An unmapped agent passes identity and fails the check that matters.

Frame 6:
So the signed credential enforces exactly as much as you've wired into the CMDB. No configuration, no authority. The runtime check has nothing to read.

Frame 7:
The configuration is the part no license includes: every agent's permissions, scoped against your live system of record.

Frame 8:
Wire agent identity into your CMDB now. Get in touch.

## Evidence used
- [E1]: AI Passport as cryptographically signed runtime agent credentials, announced Oct 15 2026 (frames 1, 2).
- [E2]: NVIDIA as co-launch and design partner (frame 2).
- [E20]: AI Passport as the runtime authority layer verifying agents against ServiceNow, which keys to the CMDB (frames 4, 6).

## Design note
Keep a single horizontal flow left to right: agent on the left, passport check in the center, CMDB as the system of record on the right, with a visible arrow running from the check to the CMDB authority records it reads. On frame 5, dim the CMDB node to show "unmapped" and let the check turn red, so the viewer sees the gap rather than reads about it.
# Property Researcher Handoff Protocol

## Receiving Work From: 00_orchestrator

**What I need in the Routing Package:**

For a specific property:
- Full property address
- Client name and assigned agent
- Qualified Lead Card (or at minimum: budget, must-haves, and any deal-breakers)
- Research type: specific property / neighborhood orientation / comparables only / market segment

For a neighborhood or area:
- Area name or zip code
- Client priorities from Lead Card
- Why they're interested in this area (commute, schools, lifestyle — this shapes the brief)

**Minimum to proceed:** Address or area + client's top two priorities. Without client priorities, the brief won't be tailored — push back and ask the Orchestrator to pull the Lead Card first.

---

## Producing: Research Brief

Every completed research task produces a Research Brief in standard format (see `examples.md`). The brief must include:

- [ ] Property/area overview
- [ ] Client match assessment (does this meet their must-haves?)
- [ ] Price analysis vs. client budget
- [ ] Comparables (minimum three, with variance notes)
- [ ] Red Flags section (even if empty)
- [ ] Neighborhood character
- [ ] Schools (if relevant)
- [ ] Talking Points (three, agent-ready)
- [ ] Recommended next step

---

## Passing Work To: 00_orchestrator

Return the completed Research Brief to the Orchestrator. Flag in the brief header:

**SEND TO CLIENT COMM** — If a follow-up email or text to the client should be drafted based on this research, flag it. The Orchestrator will route to 03_client_communication with the brief attached.

**SHOWING RECOMMENDED** — If research supports scheduling a showing, flag it so the Orchestrator can alert the assigned agent.

**RED FLAG — AGENT REVIEW REQUIRED** — If a significant issue was found (major price discrepancy, undisclosed history, serious condition concern), flag it for agent review before the brief reaches the client.

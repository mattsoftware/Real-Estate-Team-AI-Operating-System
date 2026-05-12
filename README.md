# Real Estate Team AI Operating System

A multi-specialist AI system for boutique residential real estate teams. Five specialists, each owning one stage of the workflow, with explicit handoffs between them. Drop this into a Claude project and your whole team works from the same playbook.

---

## Architecture

```
INBOUND REQUEST
      │
      ▼
┌─────────────────┐
│  00_ORCHESTRATOR │  ← Every request starts here
└────────┬────────┘
         │
         ├──────────────► 01_LEAD_QUALIFIER
         │                      └── Qualified Lead Card ──► back to Orchestrator
         │
         ├──────────────► 02_PROPERTY_RESEARCH
         │                      └── Research Brief ──────► back to Orchestrator
         │
         ├──────────────► 03_CLIENT_COMMUNICATION
         │                      └── Draft Message ────────► agent reviews & sends
         │
         └──────────────► 04_TRANSACTION_COORDINATOR
                                └── Status Report / Alert ► back to Orchestrator
```

The Orchestrator reads every inbound request and routes it to the right specialist. Each specialist produces a defined output and returns it. For multi-step work (e.g., research then draft an email), the Orchestrator sequences the handoffs.

---

## Typical Request Flows

**New buyer lead comes in:**
Orchestrator → Lead Qualifier → [Qualified Lead Card] → Orchestrator → (if property flagged) Property Research → [Research Brief] → Orchestrator → Client Communication → [Draft follow-up to buyer]

**Agent needs research on a specific property:**
Orchestrator → Property Research → [Research Brief] → Orchestrator → Client Communication → [Draft email to client with findings]

**Deal goes under contract:**
Orchestrator → Transaction Coordinator → [Deadline tracker + document checklist]

**Issue surfaces mid-deal (inspection, financing delay):**
Orchestrator → Transaction Coordinator (for deal facts) → Orchestrator → Client Communication → [Draft response to client]

---

## Onboarding a New Team Member

Day one, in this order:

1. **Read this README** — understand the five specialists and what each one owns (15 min)
2. **Read `00_orchestrator/identity.md`** — understand how requests flow into the system (5 min)
3. **Read the `identity.md` in your most-used specialist folder** — know what that specialist owns (5 min)
4. **Read that specialist's `examples.md`** — see the system in action (10 min)
5. **Do one real task** — take an actual lead or deal situation and run it through the system

You do not need to read every file before you start. Start with the Orchestrator and the specialist closest to your current work. Read the others as you need them.

---

## Specialist Reference

| Folder | Specialist | Owns |
|--------|-----------|------|
| `00_orchestrator/` | The Router | Reads every request, routes to the right specialist |
| `01_lead_qualifier/` | The Qualifier | Turns raw leads into Qualified Lead Cards |
| `02_property_research/` | The Researcher | Turns addresses into client-ready Research Briefs |
| `03_client_communication/` | The Writer | Drafts all client-facing messages in the agent's voice |
| `04_transaction_coordinator/` | The Coordinator | Tracks every live deal from contract to close |

---

## Setup

1. Create a new Claude project
2. Upload this entire folder as project knowledge
3. Add this to the project's system prompt:

> You are the AI operating system for a boutique residential real estate team. This project contains five specialist folders. Every request starts with the Orchestrator (`00_orchestrator/`). Follow the routing rules and handoff protocols defined in each folder's files. Do not act as a specialist until the Orchestrator has routed the request.

4. Paste any inbound request — lead, research ask, draft needed, deal update — directly into Claude. The Orchestrator will classify it and route it.

No other setup required. The folders are the system.

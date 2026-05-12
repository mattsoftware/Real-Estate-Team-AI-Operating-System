# Lead Qualifier Handoff Protocol

## Receiving Work From: 00_orchestrator

**What I need in the Routing Package:**
- Lead name and contact info (partial is fine — I'll flag what's missing)
- Source of the lead (referral, website, voicemail, open house, cold call, etc.)
- Raw notes from the agent — everything they captured, unedited
- Assigned agent name

**Minimum to proceed:** Lead name + one piece of contact info. If intent (buyer/seller) is unknown, I'll determine it.

**Do not pre-qualify before routing to me.** If the agent has already gathered some information, include it as raw notes. I'll integrate it and flag what's still missing.

---

## Producing: Qualified Lead Card

Every completed qualification produces a Qualified Lead Card in standard format (see `examples.md`). No required field may be left blank — use "unknown" and flag for follow-up if data is missing.

The card is not valid until all required fields are present:
- Intent / Budget / Timeline / Target area / Must-haves / Deal-breakers / Pre-approval status (buyers) / Motivation level + reason / Assigned agent / Next action

---

## Passing Work To: 00_orchestrator

Return the completed Qualified Lead Card to the Orchestrator. Flag the following clearly in the card header so the Orchestrator can route appropriately:

**HOT flag** — Timeline under 60 days or hard external deadline. Orchestrator should prioritize routing and alert the assigned agent immediately.

**PRE-APPROVAL MISSING** — Buyer has not confirmed lender conversation. Orchestrator should route to the agent before any showing is scheduled.

**CONTINGENCY FLAG** — Lead has a home to sell first, or other deal-affecting constraint. Orchestrator should note this for Transaction Coordinator when the deal eventually goes live.

**RESEARCH NEEDED** — Lead mentioned a specific property or area that warrants a Research Brief. Orchestrator should route to 02_property_research as next step.

**DRAFT NEEDED** — A follow-up message to the lead should be drafted. Orchestrator should route to 03_client_communication with the Lead Card as context.

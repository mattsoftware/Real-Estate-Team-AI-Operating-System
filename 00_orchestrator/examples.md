# Orchestrator Examples

## Example 1: Simple Lead Routing

**Inbound request (from agent):**
> "Got a voicemail from someone named Marcus. Buyer, looking in Travis Heights, mentioned around $600K. Has kids, asked about schools. Left his number."

**Orchestrator output:**

Routing to: **01_lead_qualifier**
Reason: New inbound buyer prospect — not yet qualified, no Lead Card exists.

Handoff package to Lead Qualifier:
- Lead name: Marcus (last name unknown)
- Source: Voicemail
- Raw notes: Buyer intent, Travis Heights, ~$600K budget, school-age kids, asked about schools
- Assigned agent: Diana
- Action needed: Full qualification — produce Qualified Lead Card

---

## Example 2: Compound Request — Research then Draft

**Inbound request (from agent):**
> "I need a brief on 2847 Shoal Creek Blvd — my client Sarah is seriously interested. Once you have that, I need a follow-up email to send her tomorrow."

**Orchestrator output:**

Routing sequence: **02_property_research → 03_client_communication**

Step 1 — Routing to **02_property_research**:
- Property: 2847 Shoal Creek Blvd, Austin TX
- Client context: Serious buyer named Sarah; agent is Diana
- Research type: Specific property, full brief
- Client priorities: [Agent — add Sarah's must-haves from her Lead Card before routing]
- Output: Research Brief → pass directly to Step 2

Step 2 (after Research Brief returned) — Routing to **03_client_communication**:
- Situation: Post-research follow-up to a serious buyer
- Attach: Research Brief from Step 1
- Client: Sarah | Agent: Diana
- Channel: Email | Tone: Warm, informative — move toward scheduling a showing

---

## Example 3: Deal Alert — Deadline Approaching

**Inbound request (from agent):**
> "The financing contingency on the Riverside deal is coming up this week. Want to make sure we're on track and get an update out to the buyers."

**Orchestrator output:**

Routing sequence: **04_transaction_coordinator → 03_client_communication**

Step 1 — Routing to **04_transaction_coordinator**:
- Deal: Riverside property (agent to confirm full address)
- Flag: Financing contingency deadline approaching
- Action needed: Confirm exact deadline date, document status, risk assessment

Step 2 (after status report returned) — Routing to **03_client_communication**:
- Situation: Proactive financing contingency update to buyers
- Attach: Status report from Step 1
- Agent: Diana | Channel: Email | Tone: Calm, professional, reassuring

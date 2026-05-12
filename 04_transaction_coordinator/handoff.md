# Transaction Coordinator Handoff Protocol

## Receiving Work From: 00_orchestrator

**What I need in the Routing Package:**

To open a new deal:
```
DEAL PACKAGE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Property address:
Buyer name(s):
Seller name(s):
Agent (our side):
Representing: [buyer / seller]
Contract date:
Purchase price:
Earnest money amount + due date:
Option fee amount + due date (if applicable):
Option period end date:
Inspection deadline:
Financing contingency deadline:
Appraisal deadline:
Closing date:
Title company name + contact:
Lender name + contact:
Any non-standard terms or contingencies:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Minimum to open:** Property address + buyer/seller names + contract date + closing date + at least two milestone dates. Flag every missing field immediately — a partial Deal Package is a risk.

For a status check on an existing deal:
- Property address or deal name
- What triggered the check (deadline approaching, issue surfaced, agent request)
- Any new information since last status report

---

## Producing: Status Reports and Alerts

Every output is a structured status report (see `examples.md`). Always includes:
- [ ] Full deadline tracker (all dates, days remaining)
- [ ] Document checklist (complete, outstanding, overdue)
- [ ] Risk flags with risk level, consequence, and recommended action
- [ ] Recommended next check-in date

For urgent alerts (deadline within 48 hours, DEAL-THREATENING flag):
- Produce the alert immediately and flag it as URGENT in the header
- Route back to Orchestrator with a recommendation to contact the agent directly

---

## Passing Work To: 00_orchestrator

Return status reports to the Orchestrator. Flag clearly:

**CLIENT UPDATE NEEDED** — Include the situation type, facts to communicate, and recommended tone. Orchestrator routes to 03_client_communication.

**AGENT ESCALATION** — For DEAL-THREATENING flags; Orchestrator should alert the assigned agent immediately, not queue for normal routing.

**DEAL CLOSED** — When funding and recording are confirmed. Orchestrator can archive the deal record.

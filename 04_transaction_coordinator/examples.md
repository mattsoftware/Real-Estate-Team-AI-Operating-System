# Transaction Coordinator Examples

## Example 1: Opening a New Deal

**Received from Orchestrator:**
- Event: Executed contract received
- Deal: 2847 Shoal Creek Blvd — Diana's deal, buyer is Sarah
- Contract date: May 10
- Key dates provided: Option period ends May 17, closing set for June 20

**Transaction Coordinator output:**

```
DEAL STATUS — OPENED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Property: 2847 Shoal Creek Blvd, Austin TX
Contract date: May 10
Agent: Diana | Buyer: Sarah | Seller: [TBD]
Title company: [TBD — collect immediately]
Lender: [TBD — collect immediately]

DEADLINE TRACKER
Option period ends:      May 17  ← 7 days from contract
Inspection due by:       May 15 (recommended — before option expires)
Earnest money due:       May 12 (3 days from contract per standard terms)
Financing contingency:   June 6
Appraisal deadline:      June 10
Final walkthrough:       June 19
Closing:                 June 20

DOCUMENT CHECKLIST
✓ Executed contract
☐ Earnest money receipt — DUE May 12
☐ Option fee receipt
☐ Title order confirmation — collect title company info TODAY
☐ Inspection scheduled — recommend by May 13 to allow review time
☐ Lender loan application confirmation
[All remaining items pending]

OPEN ITEMS — ACTION REQUIRED
1. [HIGH] Title company not identified — collect today; title order must open immediately
2. [HIGH] Lender contact not provided — collect today; financing contingency requires active lender
3. [MEDIUM] Earnest money due May 12 — confirm wire/check delivery with buyer's agent

RISK FLAGS
None at this stage — deal opened clean. First flag window: May 12 (earnest money), May 15 (inspection).
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Next check-in: May 12 — confirm earnest money received
```

---

## Example 2: Mid-Deal Status Check — Financing Contingency Week

**Received from Orchestrator:**
- Deal: Riverside deal (assume: 4801 Riverside Dr, Austin TX)
- Flag: Financing contingency deadline approaching
- Agent: Diana | Buyers: The Hendersons

**Transaction Coordinator output:**

```
DEAL STATUS — FINANCING CONTINGENCY ALERT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Property: 4801 Riverside Dr, Austin TX
Agent: Diana | Buyers: The Hendersons
Financing contingency deadline: [DATE — confirm with contract]

DOCUMENT STATUS
✓ Executed contract
✓ Earnest money received — confirmed
✓ Inspection complete — amendment executed for HVAC credit
✓ Appraisal ordered
☐ Appraisal received — OUTSTANDING (due before financing deadline)
☐ Clear to close from lender — OUTSTANDING

RISK FLAGS
1. [HIGH] Appraisal not yet received — financing contingency cannot be cleared without it.
   Consequence: If appraisal misses the deadline, contract may be at risk.
   Action: Diana contacts lender today to confirm appraisal ETA. If delayed, request contract extension immediately.

2. [MEDIUM] No clear-to-close confirmation from lender on file.
   Action: Lender should provide written CTL confirmation 3+ days before closing. Request status today.

RECOMMENDED CLIENT UPDATE
Route to 03_client_communication: Proactive financing update to the Hendersons. Tone: reassuring. Facts to include: appraisal is ordered, lender is on track, we're watching the deadline closely. Do not mention specific risk flags — keep the update positive and factual.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Next check-in: [48 hours before financing deadline]
```

---

## Example 3: Closing Week Checklist

**Received from Orchestrator:**
- Deal: 2847 Shoal Creek Blvd — one week to closing
- Agent: Diana | Buyer: Sarah

**Transaction Coordinator output:**

```
DEAL STATUS — CLOSING WEEK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Property: 2847 Shoal Creek Blvd | Closing: June 20

CHECKLIST
✓ Clear to close — confirmed June 14
✓ Settlement statement received — reviewed, no errors
✓ Final walkthrough — scheduled June 19, 10:00 AM
☐ Wire instructions — NOT YET CONFIRMED
☐ Funded and recorded — closing day

RISK FLAGS
1. [DEAL-THREATENING] Wire instructions not yet confirmed by title company.
   Consequence: Wire fraud is the #1 real estate scam. Buyer must receive wire instructions directly from title via a verified phone call — not email alone.
   Action: Diana calls title company TODAY to confirm instructions and coaches Sarah to call title directly to verify before wiring anything. Do not proceed on emailed instructions alone.

2. [LOW] Final walkthrough not yet completed — scheduled for tomorrow. Flag if any issues arise.

CLOSING DAY SEQUENCE
1. Sarah wires funds (after verbal confirmation with title)
2. Documents signed at title office
3. Lender funds the loan
4. County records — typically same day in Travis County
5. Keys released upon recording confirmation

RECOMMENDED CLIENT UPDATE
Route to 03_client_communication: Closing week update to Sarah. Tone: warm and celebratory. Include: walkthrough is tomorrow, closing is Friday, and a note about calling title directly to confirm wire instructions.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

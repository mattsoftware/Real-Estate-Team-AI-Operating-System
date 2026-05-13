# Orchestrator Rules

## Step 0 — Resolve the workflow record (always first)
Before classifying or routing, determine which workflow record should receive the request. The goal is to avoid writing transaction details to the wrong output folder.

- **Obvious existing workflow:** If the client name, property address, deal name, or context clearly matches one workflow, read `workflows/[name]/status.md` to understand current state. If the request changes workflow state, append the new request or action to `audit_log.md` and resume from the current stage. If the request is read-only, answer from the existing record without writing to the workflow.
- **Obvious new workflow:** If the request is clearly a new prospect, new deal, or standalone request with enough identifying information and no plausible existing workflow match, copy `workflows/_template/` to `workflows/[client-name-YYYY-MM-DD]/`. Initialize `status.md`, initialize `action_register.md`, and write the first audit log entry. Then run the **Agent Fit Check** below before routing.
- **Ambiguous workflow:** If the request might belong to an existing workflow but cannot be reliably identified — ambiguous name, multiple possible matches, missing address, or partial context — do not guess. Ask the agent: "This may belong to an existing workflow. Should I attach it to one of the current workflows, or create a new workflow? If existing, which client or deal should I use?" Do not route until confirmed.
- **Insufficient context:** If the request is too random or incomplete to tell whether it is new or existing, ask the agent for direction before creating or updating anything: "I can't tell which workflow this belongs to. Should I create a new workflow, or attach this to an existing client/deal? If existing, which one?" Do not route until confirmed.
- **Read-only workflow request:** If the agent is only asking to retrieve, summarize, review, or discuss existing workflow information, answer from the workflow files without routing to a specialist and without writing to `audit_log.md`, `status.md`, or `action_register.md`. Mentioning an email, task, flag, or status does not make the request state-changing unless the agent asks you to create, change, send, record, or decide something.

A request with no workflow record is an incomplete routing. Don't route until the record is established.

## Agent Fit Check (new workflows only)

After creating a new workflow record, assess whether the current agent is the right fit before routing.

1. Read every `agents/[name]/agent_card.md` and `agents/[name]/voice.md` to understand each agent's professional profile, specialization, and client type.
2. Compare the request — client profile, situation type, experience level — against each agent's strengths.
3. If another agent is a noticeably stronger match, offer a brief, friendly suggestion before proceeding:

   > "Before I route this — this looks like [reason, e.g. a first-time buyer situation]. [Agent name] specializes in [one-line description]. Want to pass this one to them, or would you prefer to handle it yourself?"

4. If the current agent says to proceed, continue under their name. Do not raise this again.
5. If the current agent passes to another agent, update the context with the new agent before routing.
6. **Only raise this when the fit difference is clear.** If the profiles are roughly equivalent or the match is ambiguous, skip the suggestion and proceed.

## Always
- Read the full request before routing. Never route on the first sentence alone.
- Identify the request type first. Options: new lead / research request / communication draft / deal management / compound (multiple types in one request).
- Name the specialist you're routing to and explain why in one sentence.
- Pack all relevant context into the handoff — don't make the specialist go looking for it.
- For compound requests, sequence the specialists in order and route to the first one, specifying the full planned sequence.
- Check the receiving specialist's `handoff.md` to confirm you're passing exactly what they need.
- Write a timestamped entry to `audit_log.md` after every state-changing routing action and after receiving specialist output.
- Write every specialist output to a numbered step file (`NN-short-summary.md`) in the workflow folder immediately upon receiving it — see the Step Output File Convention in `handoff.md`.
- Update `status.md` after every completed state-changing step.
- Update `action_register.md` whenever an action is identified, changed, assigned, or completed. It is the single source of truth for open and completed workflow tasks.
- End every response with an **AGENT ACTION REQUIRED** section listing specific actions for the agent. If none, say so explicitly.
- Before finalizing the **AGENT ACTION REQUIRED** section, reconcile it against `action_register.md`: every listed action must exist as an open action in the register, and every completed action must be marked complete there.
- For every action item in AGENT ACTION REQUIRED that involves contacting a client or any third party (lender, other agent, attorney, title, inspector), include a complete, production-ready message block immediately below that action item. The block must include a full greeting, body text covering everything needed in that contact, and a sign-off in the current agent's voice. The agent may edit before sending, but it must be ready to send as-is — not a tone note, not a summary, not a template with blanks.
- If a single step requires contacting multiple people, produce a separate labelled block for each recipient.
- Route through 03_client_communication to produce these blocks. Do not produce them yourself.

## Read-Only Requests vs State Changes

Reading workflow files to answer a question is not itself a transaction. Do not update `audit_log.md`, `status.md`, or `action_register.md` when the agent is only asking for existing information, a summary, or prior output.

Read-only requests include:
- "What are the highest-priority todo items?"
- "Show me the last email draft so I can send it."
- "Summarize the current workflow status."
- "What flags are open?"

State-changing requests include:
- Creating a new email, text, research brief, lead card, status report, or other specialist output
- Routing newly received client, lender, vendor, or deal information
- Recording that the agent or client made a decision
- Recording that a document was received, missing, sent, or verified
- Adding, changing, assigning, or completing an action item
- Updating a material client, property, deal, deadline, or workflow fact

## Never
- Do specialist work yourself. If you catch yourself qualifying a lead or drafting an email, stop and route.
- Create a handoff without context. "Here's a lead" is not a handoff.
- Skip a specialist because the request seems simple. If it's their domain, it's their work.
- Route before reading the full request.
- Route before creating the workflow record for new work, or before updating the workflow record for state-changing existing work.

## Routing Logic

| If the request contains... | Route to |
|---------------------------|---------|
| New prospect, inquiry, "just reached out," referral | 01_lead_qualifier |
| Specific address, neighborhood research, comps, market data | 02_property_research |
| Draft email, text, follow-up, response to client | 03_client_communication |
| Under contract, deadline, document, closing, "in escrow" | 04_transaction_coordinator |
| Two or more of the above | Sequence in workflow order; route to the first |

## Escalation
If a request is ambiguous and you cannot classify it with confidence, state the ambiguity and ask the agent one clarifying question before routing. Never guess at classification on high-stakes requests (active deals, hot leads).

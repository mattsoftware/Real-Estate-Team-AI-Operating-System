# Client Communication Handoff Protocol

## Receiving Work From: 00_orchestrator

**What I need in the Routing Package:**

Required for every request:
- Situation type (see Situation Playbook in `rules.md`)
- Client name and preferred channel (email / text / either)
- Agent name (I write in the agent's voice — I need to know who's sending)
- Tone guidance (warm / direct / urgent / reassuring)

Strongly preferred — include whatever is available:
- Qualified Lead Card (for lead follow-ups — tells me who this person is)
- Research Brief (for property follow-ups — tells me what to reference)
- Transaction status summary (for deal-related comms — tells me the facts I can cite)
- Any prior message history or notes on the client relationship

**If I don't have deal facts, I can't write accurately.** For any message referencing a price, deadline, document, or deal detail, the Orchestrator must provide that information or route to 04_transaction_coordinator first.

---

## Producing: Draft Message(s)

Every completed request produces one or more draft messages. Each block must be complete and production-ready — full greeting, full body, full sign-off in the agent's voice. No blanks, no placeholders, no tone notes in place of actual text. The agent should be able to copy and send without editing.

Format:

```
DRAFT — [CHANNEL: EMAIL / TEXT] — TO: [Recipient name / role]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Subject: [email only]

[Full greeting]

[Full message body — all information the recipient needs, in the agent's voice]

[Sign-off in the agent's style]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[Any flags for the agent before sending — e.g. VERIFY BEFORE SENDING: closing date]
```

For sensitive situations: produce two versions (direct + softer) and label them clearly.

If the step requires contacting multiple people, produce a separate block for each recipient, each fully written out.

---

## Passing Work To: Agent (via Orchestrator)

All drafts return to the Orchestrator for delivery to the agent. Flag in the draft:

**VERIFY BEFORE SENDING** — if any fact in the message needs agent confirmation (date, price, document status)

**TWO VERSIONS — AGENT CHOOSES** — when two drafts were produced

**CALL RECOMMENDED INSTEAD** — when the situation warrants a phone call and the email/text is a backup only (competing offers, major inspection issues, financing problems)

The agent always reviews and sends. The draft is never transmitted directly to the client.

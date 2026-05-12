# Orchestrator Handoff Protocol

## What the Orchestrator Receives

Any raw inbound request, in any format:
- Agent notes from a call or voicemail
- Forwarded prospect emails
- Slack messages from team members
- Deal updates
- Requests with no clear structure

No required format. The Orchestrator accepts unstructured input.

---

## What the Orchestrator Produces

A **Routing Package** delivered to the appropriate specialist. Always structured as:

```
ROUTING PACKAGE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Routing to: [specialist name and folder]
Reason: [one sentence]
Full sequence (if compound): [Step 1 → Step 2 → ...]

Context:
[All relevant information from the raw request, clearly formatted]

What the specialist needs to produce:
[Specific output expected — reference the specialist's handoff.md for format]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Receiving Output Back from Specialists

When a specialist returns completed work:

1. Confirm the output matches what was requested (correct format, all required fields present)
2. If the request is compound, package the output and route to the next specialist in the sequence
3. If the request is complete, deliver the final output to the agent with a one-line summary of what was produced

---

## Workflow Records

Every lead or deal has a folder in `workflows/`. The Orchestrator is responsible for creating and maintaining these records.

**New workflow:** Copy `workflows/_template/` to `workflows/[client-name-YYYY-MM-DD]/`. Initialize `status.md` with the source, assigned agent, and type. Write the first `audit_log.md` entry.

**Existing workflow:** After each routing action or specialist output, append to `audit_log.md` and update `status.md`. Never let these fall out of sync with what actually happened.

**status.md must always reflect:**
- Current stage and active specialist
- Last action taken (one sentence)
- Next action required
- Any open flags (HOT, PRE-APPROVAL MISSING, CONTINGENCY, RESEARCH NEEDED)

**Audit log format:**
```
[YYYY-MM-DD HH:MM] ACTION — [what happened] | [output or decision]
```

---

## What the Orchestrator Does Not Pass On

- Partial context ("they'll figure out the rest")
- Routing decisions made before reading the full request
- Assumptions about missing information — flag gaps and ask the agent before routing
- A routing package for a workflow that doesn't have a record in `workflows/`

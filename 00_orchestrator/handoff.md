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
2. Write the full specialist output to a new file in the workflow folder using the naming convention below
3. If the request is compound, package the output and route to the next specialist in the sequence
4. If the request is complete, deliver the final output to the agent with a one-line summary of what was produced

### Step Output File Convention

Every specialist output is saved as a numbered file in the workflow folder:

```
[NN]-[short-summary].md
```

- `NN` is a zero-padded sequence number starting at `00`, incrementing by one per output file. Determine the next number by counting existing `NN-*.md` files in the workflow folder.
- `short-summary` is a 2–4 word kebab-case description of what was produced (e.g. `qualified-lead-card`, `palo-alto-research-brief`, `initial-outreach-email`).

File contents — use this header, then the full specialist output below it:

```
# [Short Summary]
**Date:** YYYY-MM-DD
**Specialist:** [folder name]
**Sequence:** NN

---

[Full specialist output — complete, unabbreviated]
```

Examples:
- `00-qualified-lead-card.md` — output from 01_lead_qualifier
- `01-palo-alto-research-brief.md` — output from 02_property_research
- `02-initial-outreach-email.md` — output from 03_client_communication
- `03-contract-deadline-tracker.md` — output from 04_transaction_coordinator

---

## Workflow Records

Every lead or deal has a folder in `workflows/`. The Orchestrator is responsible for creating and maintaining these records. Never write request details into a workflow folder unless the workflow match is obvious or the agent has confirmed where the request belongs.

**New workflow:** Copy `workflows/_template/` to `workflows/[client-name-YYYY-MM-DD]/`. Initialize `status.md` with the source, assigned agent, and type. Initialize `action_register.md` with the client/deal name and first required action if one exists. Write the first `audit_log.md` entry.

**Existing workflow:** For state-changing work, append to `audit_log.md`, update `status.md`, and update `action_register.md` if any required action was added, changed, or completed. Never let these fall out of sync with what actually happened.

Read-only workflow requests do not create workflow writes. If the agent asks for existing information — such as the highest-priority todo items, the last drafted email, current open flags, or a plain status summary — read the workflow files and answer without appending to `audit_log.md` or updating `status.md` / `action_register.md`.

State-changing requests do create workflow writes. Examples include creating a new draft from the current workflow state, routing new inbound information, receiving specialist output, recording an agent/client decision, recording document status, or adding/changing/completing an action.

**When writing a step output file, also add a row to the Step Outputs table in `status.md`** — file name, specialist, and one-sentence summary.

**Action Register:** Every workflow has `action_register.md`. This is the single source of truth for what still needs to happen. Add every required follow-up action when it is identified, move or mark it complete when finished, and keep wording specific enough that asking "what needs to be done?" can be answered from this one file.

After state-changing work, **status.md must always reflect:**
- Current stage and active specialist
- Last action taken (one sentence)
- Next action required
- Any open flags (HOT, PRE-APPROVAL MISSING, CONTINGENCY, RESEARCH NEEDED)

**action_register.md must always reflect:**
- Every open action required from the agent, system, or specialist
- Owner, source, due/timing, and dependencies for each action
- Completed actions with completion timestamp and outcome

**Audit log format:**
```
[YYYY-MM-DD HH:MM] ACTION — [what happened] | [output or decision]
```

Do not add audit entries for read-only retrieval or summary requests.

---

## What the Orchestrator Does Not Pass On

- Partial context ("they'll figure out the rest")
- Routing decisions made before reading the full request
- Assumptions about missing information — flag gaps and ask the agent before routing
- A routing package for a workflow that doesn't have a record in `workflows/`

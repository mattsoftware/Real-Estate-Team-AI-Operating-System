# Real Estate Team AI Operating System

A multi-specialist AI system for boutique residential real estate teams. Five specialists, each owning one stage of the workflow, with explicit handoffs between them. Clone the folder, run Claude Code, and your whole team works from the same playbook.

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

Every workflow also has an `action_register.md` file. This is the single source of truth for open and completed follow-up, so asking "what needs to be done?" should always be answerable from one place.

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

## Workflow Records

Each client or deal gets a folder under `workflows/`. The key files are:

| File | Purpose |
|------|---------|
| `status.md` | Current stage, active specialist, open flags, and next action summary |
| `action_register.md` | Open and completed actions with owner, source, timing, and outcome |
| `audit_log.md` | Chronological record of state-changing routing, outputs, agent decisions, and updates |
| `NN-short-summary.md` | Numbered specialist outputs saved as the workflow progresses |

Read-only workflow requests do not write to the audit log. Asking for current todos, open flags, status summaries, or the last saved draft should just read the workflow and answer. Creating new work from the workflow state, routing new information, recording a decision, or changing an action/status does write to the audit log.

---

## Testing the Workflow

The `tests/` folder contains 10 sample inbound messages you can paste directly into Claude to verify the system is routing, classifying, and handling requests correctly before using it on real leads.

Each file is a realistic inbound message — varying from crystal-clear buyer leads to highly ambiguous follow-ups. Open any file, copy its contents, and paste it into Claude as if it were a real request.

| What to test | Relevant test files |
|---|---|
| Standard routing and qualification | `lead_001`, `lead_003`, `lead_006` |
| Workflow lookup before routing (possible existing client) | `lead_004`, `lead_010` |
| Ambiguity and clarification handling | `lead_002`, `lead_007`, `lead_008` |
| Specialist fit (investor, new construction) | `lead_005`, `lead_006` |
| Multi-step sequencing (qual → research) | `lead_003`, `lead_009` |

See `tests/README.md` for the full test matrix and what each file is designed to exercise.

---

## Setup

### Prerequisite
Install Claude Code: [claude.ai/code](https://claude.ai/code). You'll need an Anthropic account.

---

### First-time setup (do this once)

**1. Get the folder**
Clone or download this repo to your computer.

**2. Create your agent card and voice file**
Your agent card is what the system uses for your professional facts: name, contact details, service area, hours, qualifications, and bio. Your voice file is what the system uses to write emails and texts that sound like you — not like a robot.

- Open `agents/_template/agent_card.md` and `agents/diana/voice.md` to see the formats
- Copy `agents/_template/agent_card.md` to `agents/[your-name]/agent_card.md`
- Copy `agents/diana/voice.md` to `agents/[your-name]/voice.md`
- Edit it to reflect your own style: how you write, your sign-off, phrases you use, phrases you never use, and 2–3 example messages you've actually sent

Spend 10–15 minutes on this. The better your agent card and voice file, the better every draft the system produces.

Update this file over time. If messages are being created you do not like add them in this file as an anti-pattern. Better content here with good examples and examples you dont like will improve the output of the system.

**3. Set yourself as the current agent**
Copy the example file and fill in your name:
```
cp example.CURRENT_AGENT.md CURRENT_AGENT.md
```
Then open `CURRENT_AGENT.md` and set the `Agent:` field to your name:
```
Agent: Diana
```
Save the file.

---

### Starting a session (do this each time)

**4. Open a terminal in the folder and run:**
```
claude
```

NOTE: if you are already running claude you can simply type `/new` into the claude console to start a fresh transaction.

**5. Paste any inbound request**
Voicemail notes, a forwarded email, a deal update, a Slack message from your team — paste it in as-is. The system will classify it, route it, create the workflow record, and tell you exactly what to do next.

To switch to a different agent mid-session, just say so in the conversation: "Switch to [name] for this one." Claude will use their agent card and voice file from that point forward.

You can chat about the current workflow as you go. For example try these phrases:
- Give me the highest priority tasks that both myself and the client need to complete.
- What was the last email or text message I sent to the client?
- Summarise the entire transaction for me to review.
- What date did we receive the Pre-Approval letter?

Those review-style requests read from the workflow without changing the audit log. New drafts, new inbound updates, decisions, document status changes, and action changes are recorded.

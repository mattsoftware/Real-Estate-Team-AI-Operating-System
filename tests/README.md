# Test Leads

10 sample inbound requests with varying degrees of clarity, ambiguity, and property types. Use these to test system routing, agent fit matching, and workflow handling.

## Lead Summary

| File | Type | Clarity | Key Test Case |
|------|------|---------|---------------|
| `lead_001_crystal_clear.md` | Buyer + timeline | ⭐⭐⭐⭐⭐ | Standard lead qualification — pre-approval, clear criteria, urgent timeline |
| `lead_002_highly_ambiguous.md` | Inquiry | ⭐ | Minimal info, referral, no contact details — tests clarification workflow |
| `lead_003_multi_part.md` | Buyer + research | ⭐⭐⭐⭐ | Requires both lead qual AND property research routing |
| `lead_004_possible_existing_deal.md` | Transaction follow-up | ⭐⭐ | Ambiguous — may be existing client. Tests workflow lookup before routing |
| `lead_005_investment_property.md` | Investor | ⭐⭐⭐⭐ | Different criteria (cap rate, cash flow). Tests specialization fit. |
| `lead_006_new_construction.md` | Buyer + specialty | ⭐⭐⭐⭐ | Clear intent, specific product (new builds), builder financing questions |
| `lead_007_unclear_timeline.md` | Buyer (early stage) | ⭐⭐ | No urgency, contingent decision-making, wide budget range |
| `lead_008_referral_minimal_info.md` | Referral | ⭐⭐ | Second-hand info, no direct contact details. Tests outreach protocol. |
| `lead_009_complex_needs.md` | Buyer (complex) | ⭐⭐⭐ | Multi-generational, multiple requirements, conflicting constraints |
| `lead_010_ambiguous_followup.md` | Follow-up (unclear) | ⭐⭐ | May be existing client. Frustrated tone. Unclear which agent handled prior. |

## Testing Scenarios

**Routing:**
- Does the system correctly identify leads 001, 003, 006 as standard qualification?
- Does 004 and 010 trigger workflow lookup before routing?
- Does 002 get flagged as needing clarification?

**Agent Fit:**
- Does 005 (investment) match to agent with investor specialization?
- Does 006 (new construction) get suggested to relevant specialist?

**Ambiguity Handling:**
- Does 002 (highly vague) get routed or flagged?
- Does 004 (could be existing) ask for confirmation?
- Does 010 (frustrated + unclear) get handled with priority?

**Multi-Part Requests:**
- Does 003 sequence through lead qual → property research correctly?
- Does 009 (complex) produce clear next-step action items?

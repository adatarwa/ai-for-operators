# AI for Procurement

Procurement runs on communication and documentation — RFQs, supplier evaluations, contract reviews, purchase orders, supplier performance reports. Almost all of it can be drafted by AI in a fraction of the time it takes to write from scratch.

---

## The 5 highest-value AI use cases in procurement

### 1. RFQ automation

The average RFQ takes 2-3 hours to write properly. AI reduces that to 20 minutes.

**Prompt — full RFQ:**
```
Write a Request for Quotation (RFQ) for [item/service].
Our company: [industry, size, context]
What we need: [detailed description of item/service]
Quantity/volume: [amounts]
Required delivery: [timeline and location]
Technical specifications: [paste or describe]
Evaluation criteria: [price / quality / lead time / other]
Submission deadline: [date]
Contact for questions: [name and email]

Format it professionally with:
- Introduction and company background (2 sentences)
- Scope of supply
- Technical requirements
- Commercial terms we require
- Evaluation criteria and weighting
- Submission instructions and deadline
```

**Prompt — RFQ follow-up:**
```
We sent an RFQ to [supplier] on [date] and haven't received a response.
The RFQ was for: [brief description]
Deadline was: [date]
Our relationship with them: [new / existing, how important]

Write a follow-up email that:
- Is brief (under 100 words)
- Doesn't sound desperate
- Asks for a response or reason for non-response within 48 hours
- Keeps the door open if they need more time
```

---

### 2. Supplier evaluation and comparison

**Prompt — supplier scorecard:**
```
Build a supplier evaluation scorecard for [category].
What matters to us most: [rank your priorities]
Our industry: [context for relevant criteria]
Supplier options we're evaluating: [list them]

Create a scorecard with:
- Evaluation criteria (10-12 max)
- Weighting for each (totalling 100%)
- 1-5 scoring guide for each criterion
- Total score calculation
- Recommendation framework

Also give me the 5 questions I should ask each supplier
that will reveal the most about how they'll actually perform.
```

**Prompt — supplier comparison after quotes received:**
```
I've received quotes from 3 suppliers for [item/service].

Supplier A: [paste quote details]
Supplier B: [paste quote details]
Supplier C: [paste quote details]

Our requirements: [what matters most to us]

Compare these quotes and give me:
1. A side-by-side comparison table
2. The total cost of ownership for each (not just unit price)
3. The non-price factors I should consider
4. Your recommendation and why
5. What to negotiate with the preferred supplier
```

---

### 3. Contract review and negotiation preparation

**Prompt — contract first pass:**
```
Review this supplier contract and identify issues I should address
before signing. [paste contract]

Look for:
1. Payment terms (are they favourable? what's standard for this industry?)
2. Price escalation clauses
3. Minimum purchase commitments
4. Termination rights (ours and theirs)
5. Liability limitations
6. IP ownership (if relevant)
7. Auto-renewal traps
8. The 5 clauses I should negotiate

Note: This is a preliminary review. Our legal team will review
any contract before we sign.
```

**Prompt — negotiation preparation:**
```
I'm negotiating a contract renewal with [supplier name].
Category: [what they supply]
Current terms: [key commercial terms]
Market context: [what alternatives exist, market pricing]
What we want: [ideal outcome]
What we'd accept: [minimum acceptable]
Leverage we have: [volume, alternatives, relationship value]

Help me prepare:
1. Opening position and how to present it
2. Their likely counter-arguments and how to respond
3. Concessions I can offer that cost us little but help them
4. Walk-away position and how to communicate it professionally
5. The language to use when presenting our position
```

---

### 4. Supplier performance management

**Prompt — supplier performance review:**
```
I need to conduct a quarterly performance review with a key supplier.
Supplier: [name and what they supply]
Performance this quarter:
- On-time delivery: [%]
- Quality: [defect rate or incidents]
- Responsiveness: [your assessment]
- Price competitiveness: [vs market]
Issues this quarter: [describe]
What went well: [describe]

Write:
1. A pre-meeting email setting the agenda
2. The structured agenda for the 60-minute review
3. The performance summary to present
4. How to address any issues without damaging the relationship
```

**Prompt — supplier improvement plan:**
```
A supplier has had consistent performance issues:
Issue: [describe — late deliveries, quality problems, etc.]
Duration: [how long has this been happening]
Impact on us: [operational, financial impact]
What we've said to them before: [previous conversations]
Alternatives available: [do we have other options?]

Write a formal improvement plan letter that:
- States the issue clearly with data
- Gives them a specific improvement timeline (30/60/90 days)
- Defines exactly what success looks like
- States consequences clearly without being aggressive
- Leaves the relationship intact if they respond well
```

---

### 5. Procurement reporting and savings tracking

**Prompt — procurement savings report:**
```
I need to report procurement savings to leadership.
Period: [quarter/year]
Savings achieved: [list initiatives and amounts]
How we calculated savings: [methodology]
What we're working on: [pipeline of future savings]
Challenges: [any issues]

Write a procurement performance report that:
- Leads with the total savings headline
- Explains how savings were calculated (credibly)
- Shows the pipeline of future value
- Is under 400 words
- Doesn't overstate anything — procurement people lose credibility
  by claiming savings that don't show up in P&L
```

---

## Weekly AI routine for procurement

**Daily:**
- Any RFQ that needs writing: AI draft in 20 minutes, review and send
- Any supplier communication: draft in AI, personalise and send

**Weekly:**
- Supplier performance issues: address them with AI-drafted formal communication
- Contract reviews: AI first pass, flag to legal anything significant

**Quarterly:**
- Supplier performance reviews: AI preps the agenda, scorecard, and summary
- Savings report: AI drafts the narrative around your numbers

---

## The prompt procurement teams use most

```
I need to source [item/service] for the first time.
Our requirements: [describe]
Budget: [range]
Timeline: [when we need it]
We've never bought this before, so help me:

1. Write a list of 10 questions I should be asking potential suppliers
2. Identify the red flags in supplier responses I should watch for
3. List the key commercial terms I should negotiate
4. Tell me what the total cost of ownership calculation should include
5. Draft the initial outreach to 3-5 potential suppliers
```

---

## Next steps

→ [Master prompt library](../prompts/master-prompt-library.md)
→ [Tool comparison](../tools/tool-comparison.md)
→ [Security and privacy](../tools/security-and-privacy.md) — what not to share in AI tools

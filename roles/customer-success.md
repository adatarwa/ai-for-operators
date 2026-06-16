# AI for Customer Success

Customer success is a relationship function — and AI doesn't replace the relationships. What it does is eliminate the hours of documentation, communication prep, and reporting that keep CS teams from spending time with customers.

---

## The 5 highest-value AI use cases in customer success

### 1. QBR and EBR preparation

Quarterly Business Reviews are high-stakes. AI helps you prepare faster and makes the presentation sharper.

**Prompt — QBR preparation:**
```
Prepare me for a QBR with [customer name].
Customer context: [company, size, industry, how long they've been a customer]
Contract value: [ARR/MRR]
Usage data this quarter: [paste key metrics]
Goals they set at the last QBR: [what they wanted to achieve]
Progress against those goals: [how they did]
Issues this quarter: [any problems, support tickets, complaints]
Renewal date: [when]
Risk level: [red / yellow / green]

Help me:
1. Structure the 60-minute QBR agenda
2. Write the opening statement (how I'll start the meeting)
3. Prepare for the 3 hardest questions they might ask
4. Identify the expansion opportunity I should introduce
5. Define what a successful QBR looks like for this customer
```

**Prompt — QBR deck executive summary:**
```
Write the executive summary slide for our QBR with [customer].
Key accomplishments this quarter: [list]
Metrics: [paste usage/outcome data]
Goals for next quarter: [what you'll propose]
The one headline they should take away: [your main message]

Write it in 5 bullet points. Plain language. No jargon.
Each bullet under 15 words. Lead with their outcomes, not your product features.
```

---

### 2. At-risk customer management

**Prompt — churn risk assessment:**
```
Help me assess churn risk for this customer.
Customer: [brief description]
Contract value: [amount] | Renewal date: [date]
Usage trend: [increasing / flat / declining]
Recent activity: [logins, feature usage, support tickets]
Sentiment signals: [any feedback, NPS, conversations]
Champion status: [is our main contact stable?]
Business context: [any changes at their company]

Based on this, tell me:
1. Risk level (1-10) and why
2. The most likely reason they'd churn
3. What I should do in the next 14 days
4. The conversation I need to have and how to open it
```

**Prompt — at-risk customer outreach:**
```
I need to reach out to a customer who is showing churn signals.
Signals: [describe what you've noticed]
Our relationship: [how long, quality of relationship]
What they care about most: [their goals]
What we haven't delivered on: [honest assessment]

Write an email that:
- Doesn't mention the word "churn" or make it obvious I'm worried
- Opens a conversation about how things are going
- References something specific to them
- Has a clear ask (a call, a check-in)
- Is under 150 words
```

---

### 3. Onboarding plans and playbooks

**Prompt — customer onboarding plan:**
```
Create a 30-60-90 day onboarding plan for a new customer.
Customer: [company, size, use case]
What success looks like for them at 90 days: [specific outcome]
Key stakeholders on their side: [roles]
Our product/service: [brief description]
Common failure modes in onboarding: [what typically goes wrong]

Create a structured plan with:
- Week 1: Getting started (first value moment)
- Month 1: Core adoption milestones
- Month 2: Expansion and advanced use
- Month 3: Proving ROI and setting up renewal conversation
- Owner for each milestone (us or them)
- How to measure success at each stage
```

**Prompt — CS playbook for a use case:**
```
Write a customer success playbook for [specific use case or segment].
Customer profile: [describe]
Their typical goals: [what they're trying to achieve]
Common challenges: [what usually goes wrong]
Our recommended approach: [how we suggest they use the product]
Success metrics: [how we know it's working]

Format as a playbook with:
- Use case overview
- Recommended implementation approach
- Key milestones and timelines
- Success metrics
- Common mistakes to avoid
- Escalation path for issues
```

---

### 4. Executive communication

**Prompt — executive sponsor email:**
```
I need to email the executive sponsor at [customer] about [topic].
Who they are: [title, what they care about]
What I want to communicate: [the message]
What I want them to do: [the ask]
Context: [any relevant background]

Write an email that:
- Gets to the point in the first sentence
- Is under 150 words
- Respects their time — no pleasantries that waste words
- Has one clear ask
- Makes it easy for them to respond
```

**Prompt — escalation communication:**
```
We have an issue with customer [name] that needs escalating to their leadership.
What happened: [describe the incident]
Impact on them: [what it affected]
What we've done so far: [actions taken]
Current status: [where things stand]
What we're asking their leadership to do: [the ask, if any]

Write a formal escalation email that:
- Takes appropriate responsibility without over-apologising
- States the facts clearly
- Shows we have a plan
- Is professional and calm in tone
```

---

### 5. Customer health reporting and renewal preparation

**Prompt — renewal preparation:**
```
Help me prepare for a renewal conversation with [customer].
Renewal date: [date] | ARR: [amount]
Health: [red / yellow / green] | NPS: [score]
Usage: [summary of how they use the product]
Value they've gotten: [outcomes, ROI if you have it]
Issues this year: [any problems]
Expansion opportunity: [what more they could do]
My concern about the renewal: [what's at risk]

Help me:
1. Build the renewal narrative (why they should renew)
2. Quantify the ROI story (help me calculate value delivered)
3. Prepare for their top objections
4. Decide whether to introduce expansion in the renewal conversation
5. Draft the renewal proposal one-pager
```

**Prompt — customer health dashboard narrative:**
```
Write the narrative for our monthly customer health report.
Period: [month]
Portfolio overview: [number of customers, total ARR]
Health distribution: [X% green, Y% yellow, Z% red]
Accounts at risk: [list with reason]
Accounts expanding: [list with opportunity]
Churn this period: [if any, with reason]
Key actions planned: [what CS team is doing]

Write an executive summary (under 300 words) that:
- Leads with the most important news
- Is honest about risks without being alarming
- Shows the team is on top of the situation
- Ends with what leadership needs to know or do
```

---

## Weekly AI routine for customer success

**Monday:**
- Review at-risk accounts — use churn risk assessment prompt for any yellow/red
- QBR prep for any reviews this week

**Daily:**
- Customer emails and follow-ups: AI draft, personalise, send
- Any escalations: use escalation prompt to get the communication right

**Monthly:**
- Health report narrative
- Renewal pipeline review

---

## The prompt CS teams use most

```
A customer just sent me this message: [paste message]
Context about this customer: [brief background]
My relationship with them: [history]
What I think they actually need: [your read]

Help me:
1. Understand what they're really asking for (the subtext)
2. Draft a response that addresses both the stated request and the real need
3. Identify if there's a risk signal I should flag internally
4. Plan the next step beyond this email
```

---

## Next steps

→ [Master prompt library](../prompts/master-prompt-library.md)
→ [Meeting prep and followup workflow](../workflows/meeting-prep-and-followup.md)
→ [Decision making workflow](../workflows/decision-making.md)

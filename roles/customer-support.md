# AI for Customer Support

Customer support teams handle enormous volume with limited resources. AI doesn't replace the human interaction that builds loyalty — it eliminates the repetitive, formulaic work so your team can focus on the interactions that actually matter.

---

## The 5 highest-value AI use cases in customer support

### 1. Response drafting at scale

The biggest time drain in support is drafting responses to issues you've seen a hundred times. AI drafts them in seconds.

**Prompt — draft a support response:**
```
Draft a support response to this customer message:
[paste customer message]

Context:
- Our product/service: [brief description]
- What we know about their issue: [any relevant context]
- What we can offer: [solution options available]
- Account type: [free/paid/enterprise]
- Tone we use: [formal/friendly/conversational]

The response should:
- Acknowledge their frustration first (don't skip straight to the solution)
- Provide a clear, step-by-step resolution
- Offer a next step if the solution doesn't work
- Close warmly
- Under 200 words
```

**Prompt — response for a complex or escalated issue:**
```
Draft a response to an angry or escalated customer.
Their message: [paste]
The history: [what happened, any previous interactions]
What we can do: [solution options]
What we can't do: [any constraints]
Our goal: resolve the issue and retain the customer

The response should:
- Lead with empathy — they need to feel heard before they'll hear us
- Take appropriate responsibility without admitting to things we didn't do
- Be specific about what we're doing to fix it
- Give a clear timeline for resolution
- Avoid defensive language
Under 250 words.
```

---

### 2. Knowledge base and documentation

Support teams maintain more documentation than almost any other function. AI drafts help articles, FAQs, and SOPs fast.

**Prompt — help article:**
```
Write a help centre article for [topic].
Our product: [brief description]
The issue this article addresses: [what customers ask about]
The solution: [step-by-step resolution]
Common mistakes or confusion: [what trips people up]
Tone: [friendly and clear / formal / technical]

Format:
- Title (clear and searchable)
- Brief intro (what this article helps with)
- Step-by-step instructions (numbered)
- Troubleshooting section (if something goes wrong)
- Related articles to link to (suggest topics)
Under 400 words.
```

**Prompt — FAQ document:**
```
Create an FAQ document for [product feature / common issue / topic].
The 10 most common questions customers ask about this:
[list the questions if you know them, or describe the topic]

For each question:
- Clear, direct answer
- Any steps required
- When to contact support instead of self-serving

Tone: [brand voice description]
```

**Prompt — support SOP:**
```
Write a support SOP for handling [type of issue].
What triggers this SOP: [when to use it]
Step-by-step process: [your current rough process]
Decision points: [when to escalate, when to offer X vs Y]
Tools used: [systems to log in]
Scripts or templates to use: [if any exist]
Escalation path: [who to go to and when]

Format as a clear procedure a new team member can follow.
```

---

### 3. Ticket triage and analysis

**Prompt — categorise and prioritise tickets:**
```
Here are [X] support tickets from today:
[paste ticket list/descriptions]

For each ticket:
1. Category (bug / billing / how-to / feature request / complaint / other)
2. Priority (urgent / high / medium / low) and why
3. Whether it can be self-served with existing docs
4. If not, what information is needed to resolve it

Format as a table.
```

**Prompt — identify patterns in support volume:**
```
Here are the support tickets from the past [time period]:
[paste tickets or summary data]

Identify:
1. The top 5 issue categories by volume
2. Issues that take longest to resolve and why
3. Issues that keep recurring — suggest permanent fixes
4. Anything that signals a product bug or gap
5. Where we should add to or improve our documentation

This analysis is for our weekly support review.
```

---

### 4. Customer communication for incidents and outages

When something goes wrong, fast and honest communication matters more than almost anything else.

**Prompt — incident communication:**
```
Write a customer communication about [incident/outage].
What happened: [description]
Impact: [who was affected, what they couldn't do]
Status: [ongoing / resolved]
Root cause: [if known]
What we've done: [actions taken]
What we're doing to prevent recurrence: [if resolved]
ETA for resolution: [if ongoing]

Write:
1. In-app or email notification (under 100 words)
2. Status page update (under 150 words)
3. Detailed explanation for customers who ask (under 300 words)

Tone: honest, calm, and clear. Don't minimise the impact.
```

**Prompt — post-incident follow-up:**
```
Write a follow-up to customers affected by [incident].
The incident: [brief description]
Duration: [how long it lasted]
Impact on them: [what they couldn't do]
Root cause: [what caused it]
What we've fixed: [specific remediation]
What we're doing to prevent recurrence: [specific changes]

Write a follow-up email that:
- Acknowledges the impact honestly
- Explains what happened in plain language (no technical jargon)
- Shows we take this seriously
- Gives confidence this won't happen again
Under 250 words.
```

---

### 5. Support team management and quality

**Prompt — QA review of support responses:**
```
Review these support responses and evaluate their quality.
[paste 5-10 sample responses]

For each, assess:
- Empathy: did they acknowledge the customer's frustration?
- Accuracy: was the solution correct and complete?
- Clarity: was it easy to understand?
- Efficiency: did it resolve the issue or give a clear path forward?
- Tone: was it on-brand?

Give an overall quality score (1-10) for each and the one thing
that would have made each response better.
```

**Prompt — support team training material:**
```
Create training material for new support agents on [topic].
Topic: [specific skill or scenario]
Common mistakes new agents make: [list]
Our approach: [how we handle this]
Example good responses: [paste examples if you have them]
Example bad responses: [paste examples or describe]

Format as a practical guide with examples, not a policy document.
New agents should be able to read this and immediately do better.
```

---

## Weekly AI routine for customer support

**Daily:**
- Complex or escalated tickets: AI draft, agent edits, human sends
- New help articles needed: AI draft, review, publish

**Weekly:**
- Ticket pattern analysis: paste week's tickets, identify top issues
- Response quality review: AI assesses sample of responses

**Monthly:**
- Knowledge base audit: identify gaps, AI drafts missing articles
- Incident post-mortems: AI drafts the customer communication

---

## The prompt support teams use most

```
A customer is upset and threatening to cancel. Here's their message:
[paste message]

History with this customer:
- How long they've been a customer: [duration]
- Account value: [plan/spend]
- Previous issues: [any history]
- What they're currently experiencing: [the issue]

Help me:
1. Understand what they really need (it may not be what they asked for)
2. Draft a response that addresses both the problem and the emotion
3. Decide what we should offer (if anything) to retain them
4. Plan the follow-up if this response doesn't resolve it
```

---

## Next steps

→ [Master prompt library](../prompts/master-prompt-library.md)
→ [Tool comparison](../tools/tool-comparison.md)
→ [Integrations](../tools/integrations.md) — connect AI to your support tools

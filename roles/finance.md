# AI for Finance

Finance leaders deal with two kinds of work: the analysis (figuring out what the numbers mean) and the communication (explaining it to people who don't live in spreadsheets). AI accelerates both — but it's especially powerful for the communication side, which often takes as long as the analysis itself.

---

## The 5 highest-value AI use cases in finance

### 1. Board and investor reporting

Board packs and investor updates require translating complex financial reality into clear, honest narrative. This is where AI saves the most time.

**Prompt — board pack narrative:**
```
I need to write the financial narrative for our board pack.
Period: [Q/month]
Revenue: [actual vs budget vs prior period]
Gross margin: [%]
Operating expenses: [actual vs budget]
Cash: [balance and runway]
Key variances: [what was different from plan and why]
Outlook: [your view on the next quarter]

Write the financial narrative section (under 500 words) that:
- Leads with the most important headline
- Explains variances honestly with context
- Doesn't bury bad news — surfaces it clearly with the plan to address it
- Ends with what leadership needs to make a decision on
- Uses plain English, not financial jargon
```

**Prompt — investor update:**
```
I'm writing our monthly investor update.
Metrics this month: [paste key metrics]
Highlights: [what went well]
Lowlights: [what didn't]
Asks: [what you need from investors]

Write the update. Rules:
- Under 400 words
- Honest — investors know when you're spin
- Specific — no vague positive statements
- Include 1-2 things they can actually help with
```

---

### 2. Financial model narrative and scenario planning

AI doesn't build your models — but it helps you think through assumptions, stress-test scenarios, and communicate what the model says.

**Prompt — scenario analysis:**
```
Our base case financial model assumes:
- Revenue growth: [X]%
- Gross margin: [X]%
- Key cost assumptions: [list]

I need to build bear and bull cases. For each, help me:
1. Identify which assumptions are most sensitive to change
2. Suggest realistic ranges for each assumption
3. Write a one-paragraph narrative for each scenario

Bear case trigger: [what would cause the downside]
Bull case trigger: [what would cause the upside]
```

**Prompt — budget variance explanation:**
```
This month we had the following variances versus budget:
[paste your variance table or describe the variances]

For each significant variance (>5%), help me write a one-sentence
explanation that:
- States the cause clearly
- Distinguishes between one-time and recurring issues
- Indicates whether it's recoverable this quarter

Then summarise the overall picture in 3 sentences for the CEO.
```

---

### 3. Financial policy and procedure documentation

Finance teams maintain more documentation than any other function. AI drafts it.

**Prompt — expense policy:**
```
Write an expense policy for a [size] company in [industry].
Our situation: [relevant context — remote/office, travel-heavy, etc.]
What we want to achieve: [clear rules, fast reimbursement, etc.]
Specific items to address: [list categories — meals, travel, software, etc.]

Format it as a clean policy document with:
- Purpose
- Who it applies to
- Approval requirements by amount
- What's reimbursable (with limits)
- What's not reimbursable
- How to submit expenses
- Timeline for reimbursement
```

---

### 4. Communicating financial information to non-finance stakeholders

The hardest part of finance is often explaining numbers to people who don't speak finance. AI helps you translate.

**Prompt — translate for the team:**
```
I need to explain our financial situation to the all-hands meeting.
The actual situation: [explain it in financial terms]
What I want them to understand: [key takeaways]
What I don't want to cause: [unnecessary alarm / complacency / etc.]

Write a 3-minute verbal explanation using plain language.
No jargon. Assume the audience knows nothing about finance.
Use analogies where helpful.
```

**Prompt — explain a financial concept:**
```
I need to explain [financial concept — e.g. gross margin, burn rate,
unit economics, working capital] to [audience — e.g. our sales team /
the board / a new hire].

Explain it:
1. In one sentence (the simplest possible definition)
2. In a paragraph (with context for why it matters)
3. With a specific example using round numbers
4. With what a good vs bad result looks like for a company like ours
```

---

### 5. Contract and vendor financial review

Finance often reviews commercial contracts. AI helps you identify the key financial terms and risks quickly.

**Prompt — contract review:**
```
Review this vendor contract for financial and commercial risks.
[paste contract or key sections]

Identify:
1. Payment terms and cash flow implications
2. Price escalation clauses
3. Auto-renewal provisions and notice periods
4. Termination clauses and penalties
5. Any unusual financial commitments
6. The 3 things I should negotiate before signing

Note: I will verify everything with our legal team. This is a first pass.
```

---

## Weekly AI routine for finance

**Month-end close:**
- Draft board pack narrative using close numbers
- Write variance explanations for all significant items
- Prepare CFO commentary for CEO review

**Ongoing:**
- Vendor contract reviews — AI first pass, legal review second
- Translate financial updates for all-hands or team meetings
- Scenario planning as conditions change

---

## The prompt finance leaders use most

```
I'm preparing for a board/investor meeting where the numbers aren't great.
Here's the financial reality: [paste key metrics and context]
Here's our plan to address the issues: [your plan]

Help me present this honestly and clearly without:
- Being defensive
- Burying the bad news
- Overpromising the recovery
- Losing credibility with the board

Give me the opening 3 sentences and the key talking points.
```

---

## Important note on AI and numbers

**AI does not do your financial analysis.** You put numbers in; AI helps you explain and communicate them. Never ask AI to generate financial projections from thin air — it will produce plausible-looking numbers that are invented.

Use AI for: narrative, communication, structure, policy documents, contract review.
Use your models and judgment for: the actual numbers.

---

## Next steps

→ [Reporting and updates workflow](../workflows/reporting-and-updates.md)
→ [Decision making workflow](../workflows/decision-making.md)
→ [Master prompt library](../prompts/master-prompt-library.md)

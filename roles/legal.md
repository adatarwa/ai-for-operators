# AI for Legal (In-House Counsel and Business Legal Leads)

AI doesn't replace lawyers. It eliminates the administrative burden around legal work — first drafts, research, summarisation, communication — so lawyers can spend more time on the judgment work that actually requires them.

**Important:** Everything in this guide is about using AI to support legal work. AI output on legal matters must always be reviewed by qualified counsel before use. Never rely on AI output as legal advice.

---

## The 5 highest-value AI use cases in legal

### 1. Contract first-pass review

Reading and summarising contracts is time-consuming. AI does a first pass in minutes, flagging the sections that need your attention.

**Prompt — contract summary:**
```
Review this contract and give me a plain-language summary.
[paste contract or key sections]

Identify:
1. The key commercial terms (price, term, renewal, termination)
2. Any unusual or non-standard clauses
3. Our obligations and their obligations (separately)
4. Risk provisions — liability caps, indemnities, warranties
5. The 5 clauses I should focus on in review

Note: This is a preliminary summary for my review — I will verify all details.
```

**Prompt — redline preparation:**
```
I'm reviewing this contract on behalf of [buyer/seller/licensor/licensee].
[paste contract]

Our standard positions:
- Payment terms: [our standard]
- Liability cap: [our standard]
- Governing law: [our preference]
- Termination: [our standard]

Identify where this contract deviates from our standard positions
and draft suggested redline language for each deviation.
For review and editing by counsel before use.
```

---

### 2. Legal research and briefing

AI is strong at synthesising information on legal topics — always with the caveat that specific legal advice requires qualified counsel in the relevant jurisdiction.

**Prompt — legal concept briefing:**
```
Brief me on [legal concept/area of law] as it applies to [context].
I need to understand: [specific questions]
Jurisdiction: [country/state if relevant]
My background: [legal professional / business person needing overview]

Give me:
1. The key principles in plain language
2. The main considerations for our situation
3. What I should ask our external counsel about
4. Any recent developments I should be aware of

This is for background understanding — I will verify with qualified counsel.
```

**Prompt — regulatory landscape:**
```
Brief me on the regulatory requirements for [activity/industry/product]
in [jurisdiction].

I need to understand:
- Key regulations that apply
- Primary regulatory bodies
- Main compliance obligations
- Common compliance failures and their consequences
- What to prioritise

This is for initial scoping — I will verify with specialist counsel.
```

---

### 3. Policy and template drafting

Legal teams spend significant time drafting policies and templates. AI produces strong first drafts.

**Prompt — policy first draft:**
```
Draft a [policy name] policy for our company.
Company context: [size, industry, relevant details]
Key areas to cover: [list]
Specific situations we need to address: [any particular issues]
Tone: [formal / plain English for employees / technical]
Jurisdiction: [relevant law]

This is a first draft for legal review and customisation.
```

**Prompt — contract template:**
```
Draft a [contract type] template for our standard use case.
We are: [what your company does]
Typical counterparty: [who we contract with]
Key commercial terms to include: [list]
Risk allocation preferences: [your standard positions]
Jurisdiction: [governing law]

Draft a template with placeholders for variable terms.
Flag areas where we should seek specialist legal input.
For review by qualified legal counsel before use.
```

---

### 4. Legal communication

**Prompt — legal memo:**
```
Draft a legal memo on [topic].
To: [audience]
Purpose: [what decision or action this informs]
Key issues: [the legal questions]
Background: [relevant facts]
Conclusion I've reached: [your legal view]

Draft the memo in a format appropriate for [audience — board / CEO / business team].
For my review and finalisation.
```

**Prompt — cease and desist / formal legal letter:**
```
Draft a [letter type] regarding [situation].
Our position: [legal basis for the claim or demand]
What we want them to do: [specific demand]
Timeline: [deadline]
Consequences of non-compliance: [what we'll do]

Draft professionally. For review by qualified counsel before sending.
```

**Prompt — explaining legal issues to business stakeholders:**
```
Help me explain [legal issue/risk] to [non-lawyer audience].
The legal reality: [what the legal situation actually is]
What they need to understand: [key takeaway]
What they need to do: [action required]
What they should not do: [risk to avoid]

Write this in plain English — no legal jargon.
The goal is understanding and action, not legal precision.
```

---

### 5. Due diligence and legal review management

**Prompt — due diligence checklist:**
```
Create a due diligence checklist for [transaction type].
Transaction: [brief description]
Our role: [buyer/seller/investor/target]
Key areas of concern: [any specific risks]
Timeline: [how long we have]

Create a prioritised checklist of:
- Documents to request
- Key questions to answer
- Red flags to look for
- Issues to escalate immediately
```

**Prompt — summarise due diligence findings:**
```
Summarise the key findings from this due diligence review.
[paste due diligence notes/reports]

Format as:
- Executive summary (3-5 sentences)
- Key risks identified (ranked by severity)
- Items requiring further investigation
- Deal-breakers if any
- Recommended conditions or protections

For discussion with legal counsel and deal team.
```

---

## Weekly AI routine for legal

**Ongoing:**
- Every contract received: AI first-pass summary before detailed review
- Every policy update needed: AI draft, legal review, plain English edit
- Every legal briefing for business stakeholders: AI plain-language translation

**Project-based:**
- Due diligence: AI manages checklist tracking and summary drafts
- Regulatory change: AI briefs on changes before specialist counsel engagement

---

## The most important prompt for in-house legal

```
I'm in-house counsel at a [company size/stage] [industry] company.
A business colleague came to me with this question: [their question]
Context: [relevant business situation]

Help me:
1. Identify the key legal issues this raises
2. The questions I need to answer to advise them
3. The information I need to gather
4. How to frame my advice for a non-lawyer audience
5. Whether this requires external specialist counsel

This is for my thinking — I will prepare the actual advice myself.
```

---

## Critical reminder

AI is a research and drafting tool for legal work. It is not a substitute for:
- Qualified legal advice in the relevant jurisdiction
- Professional judgment on specific facts
- Review of final documents before use
- Advice on high-stakes or complex matters

Use AI to work faster. Use your judgment and expertise to work better.

---

→ [Master prompt library](../prompts/master-prompt-library.md)
→ [Security and privacy](../tools/security-and-privacy.md) — critical for legal teams
→ [Decision making workflow](../workflows/decision-making.md)

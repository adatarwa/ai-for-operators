# AI for Operations

Operations is the function that keeps everything else running. It's also the function that drowns in documentation, vendor communication, process work, and reporting. AI doesn't run your operations for you — but it eliminates most of the writing, formatting, and structuring that steals your time.

---

## The 5 highest-value AI use cases in operations

### 1. SOPs and process documentation

Writing SOPs is important and universally hated. AI drafts them fast. You edit and approve.

**Prompt — write a new SOP:**
```
Write a Standard Operating Procedure for [process name].
Context about our company: [industry, size, relevant details]
The process involves: [describe the steps as roughly as you know them]
Who does this process: [role/team]
How often: [frequency]
Tools used: [list any software/tools]

Format it as:
- Title and purpose (2 sentences)
- Who this applies to
- Step-by-step instructions (numbered)
- What to do if something goes wrong
- Who to contact with questions
```

**Prompt — improve an existing SOP:**
```
Here's our current SOP for [process]: [paste it]

Identify:
1. Steps that are unclear or ambiguous
2. Missing steps or decision points
3. Anything that could cause errors if followed literally
4. Suggested improvements

Then rewrite the improved version.
```

---

### 2. Vendor and supplier communication

Operations deals with vendors constantly — onboarding, issues, negotiations, renewals. AI drafts every communication.

**Prompt — vendor issue:**
```
I need to write to a vendor about [issue].
Relationship: [how long, how important]
What happened: [describe the issue]
What I want them to do: [specific ask]
Tone needed: [firm / collaborative / urgent]

Write the email. Keep it under 250 words. Be direct about what we need
and by when. Leave the door open for their explanation.
```

**Prompt — vendor evaluation:**
```
We're evaluating vendors for [category].
Our requirements: [list your must-haves]
Current vendors we're considering: [list them]

Help me build an evaluation scorecard with:
- Criteria to assess (weighted by importance)
- Questions to ask each vendor
- Red flags to watch for in their responses
- How to compare their proposals objectively
```

---

### 3. Process improvement and problem-solving

When something keeps breaking, AI helps you diagnose the root cause and design a fix.

**Prompt — process breakdown:**
```
We have a recurring problem in our [process name]:
What happens: [describe the problem]
How often: [frequency]
The impact: [cost, time, customer impact]
What we've tried: [any fixes attempted]
Team involved: [who does this process]

Run a root cause analysis. Give me:
1. The most likely root causes (not symptoms)
2. Questions to ask the team to confirm which one
3. A proposed solution for the most likely cause
4. How to prevent it from recurring
```

**Prompt — redesign a broken process:**
```
Our current process for [task] is:
[describe current process]

Problems with it:
[list what's broken]

Constraints:
- Team size: [number]
- Tools available: [list]
- Time budget: [hours per week we can spend on this]

Redesign this process to be simpler, faster, and less error-prone.
Show me before/after and explain what you changed and why.
```

---

### 4. Reporting and operational metrics

Ops teams produce a lot of reports. AI structures them, writes the narrative, and helps identify what to highlight.

**Prompt — weekly ops report:**
```
Write our weekly operations report based on these notes:
[paste your raw data and notes]

Structure it as:
- Headlines (3 bullet points — what happened this week)
- Metrics (format these numbers I'll paste: [paste metrics])
- Issues and blockers (from these notes: [notes])
- Next week priorities
- Items needing leadership attention

Audience: Executive team. They want facts, not padding.
Keep the whole thing under one page.
```

**Prompt — board reporting:**
```
I need to update the board on operations this quarter.
Key metrics: [paste them]
Major initiatives: [list them]
What went well: [your notes]
What didn't: [your notes]
Q3 plan: [your notes]

Write a board-ready operational update that:
- Leads with the most important news
- Is honest about problems without being alarming
- Shows we understand what's happening and have a plan
- Is under 500 words
```

---

### 5. Hiring and team processes

Operations leaders often own the operational side of hiring and performance management.

**Prompt — job description:**
```
Write a job description for a [role title] on our operations team.
Our company: [brief description]
What this person will do: [list the main responsibilities]
Who they'll report to: [role]
Team context: [size, how this role fits in]
Must-haves: [non-negotiables]
Nice-to-haves: [preferred but not required]

Write it in a direct, honest style. Don't make it sound like every other
job posting. Tell candidates what the job is actually like.
```

---

## Weekly AI routine for operations

**Monday (20 min):**
- Draft the week's vendor communications
- Update any SOPs that need changing based on last week

**Mid-week (10 min):**
- Any process issues that came up → use root cause prompt immediately, don't let them sit

**Friday (30 min):**
- Draft the weekly report using raw notes
- Flag anything that needs escalating

---

## The prompt that saves operations teams the most time

```
I manage operations at a [size] [industry] company.
Here's what's on my plate this week: [paste your to-do list]

For each item, tell me:
1. Whether AI can help me with it (yes/no)
2. If yes, what I should ask AI to do
3. What I still need to do myself

Then help me prioritise the list by impact.
```

---

## Next steps

→ [Decision making workflow](../workflows/decision-making.md)
→ [Reporting and updates](../workflows/reporting-and-updates.md)
→ [Master prompt library](../prompts/master-prompt-library.md)

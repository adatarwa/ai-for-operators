# AI for Product Management

Product managers live in the intersection of customer problems, business goals, and technical constraints. The job is full of writing — specs, PRDs, roadmaps, release notes, stakeholder updates — and AI handles most of that writing faster than anyone on the team.

---

## The 5 highest-value AI use cases in product management

### 1. Product requirements and specs

PRDs and feature specs are the documents PMs spend the most time on and find hardest to start.

**Prompt — feature spec / PRD:**
```
Write a product requirements document for [feature name].
Product context: [what the product does, who uses it]
The problem this feature solves: [specific customer pain]
Who experiences this problem: [user type / persona]
How we know it's a problem: [evidence — user research, support tickets, data]
What we're building: [describe the feature]
What we're NOT building (scope exclusions): [what's out of scope]
Success metrics: [how we know this worked]
Edge cases to consider: [any tricky scenarios]

Format:
- Problem statement
- Proposed solution (user stories or jobs-to-be-done)
- Functional requirements (numbered)
- Non-functional requirements
- Out of scope
- Success metrics
- Open questions
```

**Prompt — user stories:**
```
Write user stories for [feature].
User type: [who uses this]
What they're trying to accomplish: [their goal]
Current friction: [what makes this hard today]

Write 5-8 user stories in the format:
"As a [user type], I want to [action] so that [outcome]"

For each story include:
- Acceptance criteria (specific, testable conditions)
- Edge cases to handle
- Priority (must-have / should-have / nice-to-have)
```

---

### 2. Customer and market research synthesis

PMs gather research constantly — interviews, surveys, support tickets, reviews. AI helps extract insight from volume.

**Prompt — synthesise customer interviews:**
```
I've done [X] customer interviews. Here are the notes:
[paste notes]

Synthesise these into:
1. The top 3 pain points that came up most frequently
2. The language customers use to describe their problems
   (use their exact words — these are your copywriting gold)
3. Jobs-to-be-done: what are they actually trying to accomplish?
4. Insights that surprised me or contradict my assumptions
5. The feature or change most requested
6. What hypothesis these interviews confirm or kill
```

**Prompt — analyse product reviews:**
```
Analyse these [App Store/G2/Capterra/Trustpilot] reviews:
[paste reviews]

Tell me:
1. Top 5 things customers love (use their language)
2. Top 5 complaints (specific, not vague)
3. Features mentioned most often as missing
4. Which personas seem most satisfied vs most frustrated
5. Any pattern that signals a churn risk
6. What competitors are mentioned and what customers say about them
```

---

### 3. Roadmap and prioritisation

**Prompt — prioritisation framework:**
```
Help me prioritise this backlog.
Items to prioritise: [paste list]
Our current strategy/focus: [what matters most this quarter]
Constraints: [team size, tech debt, dependencies]

Apply [RICE/ICE/MoSCoW — pick one] scoring to each item.
For each give me:
- Score and reasoning
- Any dependencies I should consider
- Any items that are secretly related

Then give me your top 5 recommendations and why.
```

**Prompt — quarterly roadmap narrative:**
```
Write the narrative for our Q[X] product roadmap.
Audience: [all-hands / investors / leadership / customers]
What we're building: [list of major initiatives]
Why we're building these: [the strategic reasoning]
What we're NOT building and why: [trade-offs we made]
What success looks like at end of quarter: [outcomes]

Write a narrative (not a feature list) that explains the "why"
behind the roadmap and builds confidence in the direction.
Under 400 words.
```

---

### 4. Stakeholder communication

**Prompt — product update for leadership:**
```
Write a product update for [CEO/board/leadership team].
Period: [quarter/month]
What shipped: [list with impact]
Key metrics: [product KPIs and how they moved]
What we learned: [key insights from users]
What's next: [roadmap priorities]
Decisions needed: [anything you need from them]

Under 400 words. Lead with impact, not features.
They care about outcomes, not what was built.
```

**Prompt — explain a technical trade-off to non-technical stakeholders:**
```
I need to explain a technical decision/trade-off to [audience].
The technical situation: [describe it accurately]
The options we're considering: [list]
What I want them to understand: [the key point]
What I need from them: [a decision / alignment / information]

Explain this without jargon. Use an analogy if it helps.
Be honest about the trade-offs — don't oversimplify.
```

---

### 5. Launch and release communication

**Prompt — release notes:**
```
Write release notes for [product update / version].
What changed: [list of changes]
Why each change matters to users: [context]
Any breaking changes or things users need to do: [if applicable]
Audience: [developers / end users / enterprise customers]

Write in our tone: [describe your brand voice]
Format: clear changelog style with headers for major vs minor changes.
Lead with the most impactful change.
```

**Prompt — feature announcement:**
```
Write a feature announcement for [feature].
What it does: [description]
Who it helps: [user type]
Problem it solves: [specific pain]
How to access it: [where to find it]
Any limits or caveats: [what to know]

Write:
1. In-app notification (under 50 words)
2. Email announcement (under 200 words)
3. Blog post draft (400-600 words, tells the story of why we built it)
```

---

## Weekly AI routine for product managers

**Monday:**
- Week planning — what decisions need to be made, what context to gather
- Any stakeholder updates due — AI drafts the narrative

**Throughout the week:**
- User research sessions — AI synthesises notes immediately after
- Any spec work — AI first draft, PM edits and adds judgment

**Friday:**
- Ship update — what went out this week and what it means
- Backlog grooming prep — AI scores items ahead of planning

---

## The prompt PMs use most

```
I'm a product manager facing this decision: [describe the decision]
Stakeholders involved: [list]
What I know: [evidence and context]
What I don't know: [open questions]
My current thinking: [your instinct]
Timeline for the decision: [when you need to decide]

Help me:
1. Structure the problem — am I framing it correctly?
2. Identify what I'm missing that would change the decision
3. Think through second-order effects I might not be seeing
4. Decide how to get alignment from the stakeholders involved
5. Draft a decision memo I can share with the team
```

---

## Next steps

→ [Master prompt library](../prompts/master-prompt-library.md)
→ [Decision making workflow](../workflows/decision-making.md)
→ [Meeting prep and follow-up](../workflows/meeting-prep-and-followup.md)

# Prompting Fundamentals

You don't need to learn a new skill. You need to unlearn one bad habit: being vague.

Most people talk to AI the way they'd search Google — short, keyword-heavy, no context. That gets Google results. It gets mediocre AI output.

The operators who get extraordinary results from AI treat it like a brilliant new hire who knows nothing about their specific situation. They give context. They're specific. They tell it exactly what they want.

---

## The four elements of a good prompt

### 1. Role
Tell AI who it is, or who you are.

```
You are an experienced B2B sales coach.
```
or
```
I'm the head of operations at a 200-person logistics company.
```

This sets the frame. AI adjusts its knowledge, tone, and assumptions accordingly.

### 2. Context
Give it the situation. Don't assume it knows anything about your company, customer, or problem.

```
We've had a supplier relationship for 3 years.
They've missed delivery twice this quarter.
Our production schedule is affected.
```

More context = better output. Paste emails, documents, notes. The more it knows, the more useful it is.

### 3. Task
Be specific about what you want. Not "write an email" — write exactly what kind of email.

```
Write a firm but professional email requesting a formal explanation
within 48 hours and signalling contract review if delays continue.
```

### 4. Format
Tell it how you want the output.

```
Keep it under 200 words.
Use bullet points for the action items.
Write in a direct but not aggressive tone.
Give me 3 options, not 1.
```

---

## The techniques that work

### Give examples
If you want output in a specific style, show it an example.

```
Here's an email I wrote that I liked the tone of: [paste example]
Write the new email in a similar style.
```

### Ask for options, not one answer
```
Give me 3 different ways to handle this situation.
Then tell me which you'd recommend and why.
```

### Ask it to push back
```
I'm planning to [decision]. Tell me what could go wrong.
What am I not thinking about?
```

### Ask it to play a role
```
Play the role of a skeptical CFO reviewing my budget proposal.
Ask me the hardest questions they would ask.
```

### Chain prompts for complex tasks
Don't ask for everything at once. Build up:
```
Step 1: Summarise this document in 5 bullet points.
[get output]
Step 2: Based on that summary, what are the 3 biggest risks?
[get output]
Step 3: Draft a memo for my team addressing those risks.
```

---

## The mistakes that produce bad output

**Being too short:**
```
❌ "Write a sales email"
✓ "Write a follow-up sales email to a CFO at a 300-person manufacturing 
   company who attended our webinar last week but hasn't booked a demo.
   The email should be under 150 words, reference the webinar topic, 
   and have a single clear CTA to book a 20-minute call."
```

**Not giving context:**
```
❌ "Help me respond to this complaint"
✓ "Help me respond to this complaint. Context: [paste email]
   We're a 3-year-old SaaS company. This customer has been with us 
   18 months and pays $2,000/month. The issue was our fault — 
   a bug that caused data to display incorrectly for 48 hours."
```

**Asking for the final answer instead of options:**
```
❌ "What should I do about this employee performance issue?"
✓ "Give me 4 different approaches to this employee performance issue,
   from least to most formal, with the pros and cons of each."
```

**Not specifying the format:**
```
❌ "Analyse this market"
✓ "Analyse this market. Give me your output as:
   1. A 3-sentence executive summary
   2. Top 3 opportunities (bullet points)
   3. Top 3 risks (bullet points)
   4. One recommendation
   Keep the whole thing under 400 words."
```

---

## Advanced: The system prompt

When you want AI to behave consistently across a long session, start with a system prompt that sets the context once.

```
For this entire conversation:
- You are advising me as a business strategist with deep expertise in B2B SaaS
- I'm the founder of a 40-person company doing $3M ARR
- We sell to HR teams at mid-market companies
- Be direct. Don't hedge. Give me your actual recommendation.
- When you're uncertain, say so. Don't make things up.

Ready? Let's start.
```

Then every question in that conversation benefits from that context without you having to repeat it.

---

## The one-sentence rule

If you can write your prompt in one sentence, it probably needs more context.

If you can't explain your situation in a paragraph, you probably need to think through what you actually want before asking AI to help you with it.

The best operators treat the act of writing a good prompt as itself valuable — it forces clarity before the work begins.

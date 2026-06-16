# Security and Privacy

The most common mistake operators make with AI tools: putting confidential information into a free tool without understanding where it goes.

This guide tells you what's safe, what's not, and how to protect your company.

---

## The core rule

**Treat AI tools like a smart contractor who works for many companies.**

You wouldn't hand a contractor your entire customer database or your unreleased product roadmap on their first day. Apply the same logic to AI tools.

---

## What NOT to put in AI tools (without checking your policy)

**Personal data (GDPR/privacy risk):**
- Customer names, emails, phone numbers
- Employee personal information
- Any data that would identify a specific individual

**Confidential business information:**
- Unreleased product plans or roadmaps
- M&A discussions or target company information
- Board discussions or confidential board materials
- Investor terms and cap table information
- Competitive strategy that isn't public

**Financial information:**
- Detailed financial models with real numbers
- Non-public revenue or cost data
- Customer pricing agreements

**Legal and regulated content:**
- Attorney-client privileged communications
- HR investigation details
- Regulatory filings before they're public

---

## What IS generally safe

- Publicly available information about your company
- Generic templates you want customised
- Anonymised examples ("a software company with 200 employees")
- Internal documents where you remove names and identifying details
- Your own writing that you want edited or improved
- Research questions about industry topics

---

## How to use AI safely with sensitive content

**Anonymise before pasting:**
Replace real names with [Customer A], [Employee Name], [Company X].
The AI still helps you. The sensitive details stay safe.

**Example — instead of:**
```
Write a response to Sarah Johnson at Acme Corp who complained that
our pricing increased from $45,000 to $67,000 without notice.
```

**Write:**
```
Write a response to a customer who complained that our pricing
increased significantly without adequate notice.
The increase was about 50% over their previous contract.
```

Same quality output. No sensitive data exposed.

---

## Understanding how AI tools handle your data

**Claude (Anthropic):**
- Free tier: conversations may be used to improve the model
- Claude Pro ($20/month): stronger privacy protections
- Enterprise/Team plans: conversations not used for training
- Full policy: anthropic.com/privacy

**ChatGPT (OpenAI):**
- Free/Plus tier: conversations may be used for training (can opt out in settings)
- Team/Enterprise: conversations not used for training
- You can opt out: Settings → Data Controls → Improve the model for everyone → Off
- Full policy: openai.com/privacy

**Gemini (Google):**
- Consumer accounts: conversations reviewed by humans (can opt out)
- Google Workspace accounts: stronger protections
- Full policy: support.google.com/gemini

**Safe for most companies:** Paid tiers with training opt-out enabled, or enterprise plans.

---

## For companies with strict data policies

If your company handles regulated data (healthcare, financial services, legal) or has a strict data security policy:

1. **Check with your legal/security team** before using any AI tool for work
2. **Use enterprise plans** — they typically include data processing agreements
3. **Consider private deployments** — Anthropic, OpenAI, and Google all offer private API access where your data doesn't leave your environment
4. **Create an AI usage policy** for your team — see prompt below

---

## Creating an AI usage policy for your team

```
Help me create an AI usage policy for our company.
Company type: [industry and size]
Data we handle: [types of sensitive data]
AI tools we want to allow: [list]
Our main concerns: [privacy / security / accuracy / compliance]

Create a one-page policy that covers:
1. Which tools are approved and for what uses
2. What information is and isn't allowed in AI tools
3. How to handle AI-generated output (review requirements)
4. How to report issues
5. Consequences of misuse

Write it in plain English. Not legal language.
```

---

## The practical checklist before pasting anything into AI

☐ Does this contain real customer names or contact details? → Anonymise first
☐ Does this contain non-public financial information? → Use real numbers only on approved enterprise plans
☐ Does this contain unreleased product or strategy information? → Anonymise or don't use AI
☐ Does this contain employee personal information? → Anonymise first
☐ Would I be comfortable if this conversation were read by a third party? → If no, reconsider

If you answer yes to any of the first four, either anonymise the content or use an enterprise plan with appropriate data protections.

---

## Bottom line

AI tools are powerful and safe for most business tasks when used thoughtfully. The risk isn't the AI itself — it's putting sensitive information into a system governed by someone else's data policy.

Follow the rule: anonymise before you paste, and check your tool's data policy before using it for anything genuinely confidential.

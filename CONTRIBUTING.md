# Contributing to AI for Operators

This guide gets better when real operators share what actually works.

---

## What we need most

**Prompts that work in the real world.**
The best contributions are prompts you've used repeatedly and that consistently produce useful output. Include the context (what role, what situation) and ideally an example of the output.

**Role guides we haven't written yet.**
We're missing: Legal, Customer Support, Product Management, Engineering Leadership, Non-profit. If you run one of these functions and know what AI can do for it, write the guide.

**Corrections and improvements.**
If a prompt doesn't work as written, or if there's a better way to phrase something, open a PR with the improvement.

---

## How to submit a prompt

Use this format:

```markdown
## [Prompt name]

**When to use:** [Situation — 1 sentence]

**The prompt:**
[Full prompt with [brackets] for the parts that change]

**What good output looks like:**
[Brief description of what a useful response contains]

**Tips:**
[Any nuances — what to add, what to watch for]
```

---

## How to submit a role guide

Copy the structure from an existing role guide (e.g. `roles/sales.md`):
- Introduction (what AI does for this role — 1 paragraph)
- 5 highest-value use cases
- A tested prompt for each use case
- Weekly AI routine
- The one prompt that saves the most time
- Next steps links

Keep it practical. Every prompt should be one someone can copy and use today.

---

## What we don't want

- Generic "here are 50 prompts for marketing" lists without context
- Prompts you haven't tested
- Content that's role-specific but placed in the wrong section
- Anything that requires technical skills to use

---

## Pull request process

1. Fork the repo
2. Create a branch: `git checkout -b add-[what-you're-adding]`
3. Make your changes
4. Submit a PR with a clear description of what you added and why

PRs reviewed within 72 hours.

---

## Questions

Open a GitHub Issue with the `question` label.

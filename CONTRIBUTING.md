# Contributing to Abhishek's Personal Voice Skill

Thanks for helping improve this skill! This guide will help you understand how to contribute effectively.

---

## 📝 What You Can Contribute

### 1. **Report Issues**
Found something that doesn't feel authentic? Found a phrase that doesn't match the voice?

Create an issue with:
- What pattern/phrase felt off
- What should it be instead?
- Why it's important

### 2. **Improve Documentation**
Help make the skill easier to use:
- Clarify confusing sections in README.md
- Add new examples to EXAMPLES.md
- Expand the FAQ

### 3. **Add New Patterns**
Noticed a pattern in writing that isn't documented?

- Provide 2-3 real examples of the pattern
- Describe what makes it signature
- Explain when/how to use it

### 4. **Refine Voice Description**
Help make the voice characteristics more accurate:
- Suggest new signature phrases
- Improve tone descriptions
- Add nuance to existing guidelines

### 5. **Test the Skill**
Use it with Claude and report:
- Did the output sound authentic?
- What felt forced or unnatural?
- What was missing?

---

## 🔄 How to Contribute

### Step 1: Fork the Repository
```bash
git clone https://github.com/your-username/abhishek-voice-skill.git
cd abhishek-voice-skill
```

### Step 2: Create a Branch
```bash
git checkout -b improve/your-change
```

Examples:
- `improve/add-builder-patterns`
- `fix/clarify-emoji-usage`
- `docs/expand-examples`

### Step 3: Make Your Changes
Edit the relevant files:
- **SKILL.md** - Core voice patterns and guidelines
- **README.md** - Usage documentation
- **EXAMPLES.md** - Sample inputs/outputs
- **CHANGELOG.md** - Document your change

### Step 4: Commit with Clear Messages
```bash
git commit -m "Add new pattern for technical deep-dive posts

- Added template for explaining technical concepts
- Included 2 real examples
- Updated Voice Characteristics section"
```

### Step 5: Push and Create a Pull Request
```bash
git push origin improve/your-change
```

Then create a PR on GitHub with:
- Clear title describing the change
- Why this change improves the skill
- Any relevant examples

---

## ✅ Quality Guidelines

When contributing, please ensure:

### Documentation Quality
- [ ] Clear, specific language (not vague)
- [ ] Examples are realistic and recent
- [ ] Changes are explained with reasoning
- [ ] No typos or formatting issues

### Authenticity
- [ ] Changes reflect real voice patterns (not assumptions)
- [ ] Based on actual LinkedIn posts or writing samples
- [ ] Doesn't add generic "professional writing" advice
- [ ] Maintains the conversational, raw tone

### Completeness
- [ ] Added examples showing the pattern in action
- [ ] Updated CHANGELOG.md with your changes
- [ ] Updated relevant sections (README, EXAMPLES, SKILL)
- [ ] Explains why this pattern matters

---

## 📋 Common Contribution Types

### Adding a New Signature Phrase
```
Location: SKILL.md → Voice Vocabulary & Phrases

Before:
- "Some key takeaways are:"
- "I believe..."

After:
- "Some key takeaways are:"
- "I believe..."
- "One thing which scares me..."  [NEW - add context of where it's used]
```

### Adding a New Pattern Template
```
Location: SKILL.md → Signature Patterns

Template 4: Technical Deep Dive
[Event/Problem]
Here's what I learned about [topic]:
[Key insight 1]
[Key insight 2]
[Practical application]
```

### Improving Examples
```
Location: EXAMPLES.md

### Example [N+1]: [New scenario]

Input Prompt:
[Clear prompt requesting the content]

Output (In Abhishek's Voice):
[Generated output showing the pattern]
```

### Clarifying Guidelines
```
Location: SKILL.md → Content Guidelines

Before:
- ✅ DO: Use specific examples

After:
- ✅ DO: Use specific examples
  - Instead of: "reviewed a tool"
  - Try: "reviewed Claude API with streaming enabled"
  - Why: Readers understand context better with specifics
```

---

## 🚫 What NOT to Contribute

- **Generic writing advice** - This skill is specific to Abhishek's voice, not general PM writing
- **Unverified patterns** - Only add patterns you've seen in real posts
- **Platform-specific changes** - The skill is platform-agnostic (works for LinkedIn, blog, etc.)
- **New content types outside scope** - This focuses on public writing (LinkedIn, blogs), not internal docs
- **Emoji overhaul** - The restraint on emoji use is intentional to Abhishek's style

---

## 💬 Discussion

Before making major changes:
1. Create an issue to discuss the idea
2. Get feedback from the community
3. Then implement based on discussion

This helps ensure changes align with the skill's purpose.

---

## 🎯 Review Criteria

Your PR will be reviewed on:

✅ **Accuracy** - Does this reflect the actual voice?
✅ **Clarity** - Is it easy to understand and apply?
✅ **Examples** - Are examples realistic and helpful?
✅ **Completeness** - Does it address the full context?
✅ **Authenticity** - Maintains the conversational, pragmatic tone?

---

## 🙋 Questions?

- Open a **Discussion** for general questions
- Open an **Issue** for specific problems
- Create a **Draft PR** to discuss major changes

---

## 📚 Reference

- [README.md](README.md) - How to use the skill
- [SKILL.md](SKILL.md) - The actual skill definition
- [EXAMPLES.md](EXAMPLES.md) - Real input/output examples
- [CHANGELOG.md](CHANGELOG.md) - Version history

---

## 🙏 Thank You!

Every contribution helps make this skill more authentic and useful. Thanks for helping! 🚀

---

**Questions about this process?** Start a discussion in the Issues tab!

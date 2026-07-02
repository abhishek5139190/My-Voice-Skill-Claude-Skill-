# Abhishek Mishra's Personal Voice Skill

A Claude AI skill that captures the writing style, tone, and patterns of Abhishek Mishra—a product builder, community-focused communicator, and analytical thinker.

**Use this skill to write LinkedIn posts, social media content, blog articles, and public communications that sound authentically like Abhishek.**

---

## 📖 What is This?

This is a **Claude Skill**—a detailed prompt/guidelines file that teaches Claude how to write in a specific person's voice. It was created by analyzing real LinkedIn posts and writing samples to extract:

- **Tone & personality** (enthusiastic but grounded, analytical yet accessible)
- **Writing patterns** (event-driven narratives, contrarian insights, community credit)
- **Signature phrases** ("Some key takeaways are...", "I believe...", "the real winners will be...")
- **Structural templates** (how posts are organized, where ideas flow)
- **Content preferences** (what topics to cover, what to avoid)

## 🚀 How to Use This Skill

### In Claude.ai / Claude Desktop
1. Copy the contents of `SKILL.md`
2. Paste it at the start of your prompt to Claude
3. Then add your request. Example:

```
[Paste entire SKILL.md content here]

---

Now write a LinkedIn post about [your topic here] in my voice.
```

### In Claude API
Include the SKILL.md content in your system prompt or as part of the conversation history before making requests.

### In Claude Code / Agentic Workflows
Reference this skill when building tools that generate content on your behalf.

---

## 📁 Repository Structure

```
abhishek-voice-skill/
├── README.md                    # This file
├── SKILL.md                     # The actual skill definition
├── EXAMPLES.md                  # Sample inputs/outputs
├── LICENSE                      # MIT License
└── .gitignore                   # Standard gitignore
```

---

## 🎯 What This Skill Captures

### Voice Characteristics
- **Tone:** Enthusiastic but grounded, skeptical of hype
- **Style:** Event-driven narratives grounded in real experience
- **Personality:** Builder mindset, community-focused, practical wisdom
- **Approach:** Asks hard questions, provides contrarian takes, balances idealism with reality

### Writing Patterns
- **Structure:** Event/context → Key insights → Contrarian perspective → Gratitude/CTA
- **Format:** Often uses a/b/c numbered takeaways from learnings
- **Crediting:** Always generous with mentions and tags
- **Emoji use:** Minimal and strategic (1-2 per post maximum)

### Key Signature Phrases
- "Some key takeaways are:"
- "I believe..."
- "the real winners will be..."
- "Thanks to [person] for..."
- "Do try...", "Do check out..."
- "from a [perspective], [insight]"
- "the real challenges are..."

---

## 💻 Usage Examples

### Example 1: Event-Based Post
**Input:**
> Write a LinkedIn post about attending a product management workshop where someone talked about AI in product development.

**Output Style:**
```
Attended [event] today with [speaker]. Some key takeaways are:
a) [Insight 1]
b) [Insight 2]
c) [Insight 3]

[Optional contrarian take]

Thanks to [person] for [contribution]! 🚀
```

### Example 2: Builder Showcase
**Input:**
> I just built a React app using Claude API. Write a LinkedIn post about it.

**Output Style:**
```
[Context of what you built]

🌍 I built [what] using [tools]

Do try it out and share feedback! [link]

Thanks to [community] for the inspiration! 🚀
```

### Example 3: Contrarian Take
**Input:**
> Write about the trend of "every company is adding AI features"

**Output Style:**
```
[Observation about trend]

[Surface-level take everyone makes]

BUT [Your contrarian, pragmatic take]

[Specific example or reality check]

The real [opportunity/challenge] will be [your unique perspective]
```

---

## ✅ What To Do (Best Practices)

- ✅ Start posts with concrete events/context
- ✅ Extract 2-3 key insights per post
- ✅ Include contrarian or practical perspective
- ✅ Credit people generously with names/tags
- ✅ Use specific examples (tools, numbers, names)
- ✅ End with gratitude, CTA, or community appreciation
- ✅ Write about: learnings, builder experiences, product trends, community events

## ❌ What NOT To Do

- ❌ Lead with abstract philosophy (ground in experience first)
- ❌ Over-use emojis (max 1-2 per post)
- ❌ Forget to credit people and organizers
- ❌ Abandon practicality for idealism
- ❌ Use corporate jargon without grounding it
- ❌ Make everything about yourself (center the community)
- ❌ Share "hot takes" without backing them up with real experience

---

## 📊 How This Skill Was Created

This skill was created by:
1. **Analyzing real LinkedIn posts** - Extracting patterns from actual published content
2. **Identifying voice patterns** - What makes this writing distinctive?
3. **Documenting communication style** - How are ideas structured and presented?
4. **Creating templates** - What patterns repeat across different post types?
5. **Building guidelines** - What to do, what to avoid, what's signature

The skill was refined iteratively to ensure it captures the authentic voice, not a generic "professional" style.

---

## 🔄 How to Iterate & Improve This Skill

This is a **living document**. As you use this skill, you'll discover:
- Phrases or patterns I missed
- Tones that don't feel authentic
- New content types to add templates for
- Guidelines that need refinement

**To improve the skill:**
1. Note what felt off when Claude used it
2. Update SKILL.md with corrections/additions
3. Add new examples to EXAMPLES.md
4. Commit and push to refine iteratively

---

## 🤝 Usage Rights

This skill is based on publicly published LinkedIn posts and writing samples. You own this skill and can:
- ✅ Use it with Claude to generate content in your voice
- ✅ Share it with others
- ✅ Modify it for your needs
- ✅ Build tools/workflows that use it

---

## 📚 Related Resources

- **Claude Skills Documentation:** https://docs.claude.com (Coming Soon)
- **Prompt Engineering Guide:** https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview
- **HelloPM AI Builder Series:** (AI Builder Assignment 2)

---

## 🏷️ Tags & Metadata

- **Author:** Abhishek Mishra
- **Voice Type:** Product Manager, Builder, Community-Focused Communicator
- **Content Focus:** LinkedIn posts, blog articles, social media content
- **Tone:** Analytical, conversational, contrarian
- **Hashtags:** #BuildInPublic #HelloPM #ProductManagement

---

## ❓ FAQ

**Q: Can I use this skill to impersonate Abhishek on social media?**
A: No. This skill is for Abhishek's personal use or with explicit permission. It captures a writing style, not an identity.

**Q: Will posts generated with this skill be indistinguishable from manually written ones?**
A: No. This skill is a *guide* to help Claude get closer to the voice. The best results come from Claude generating a draft and you editing/personalizing it further.

**Q: How often should I update the skill?**
A: Update it whenever you notice patterns that aren't captured, or when your voice evolves significantly.

**Q: Can I share this publicly on GitHub?**
A: Yes! Feel free to share your voice skill publicly so others can learn from your writing style.

---

## 📝 License

MIT License - Feel free to use, modify, and share.

---

## 👤 About

**Created:** 2026
**Purpose:** Capture Abhishek Mishra's authentic voice for use with Claude AI
**Part of:** AI Builder Series by HelloPM (Assignment 2)

---

**Questions or feedback?** Create an issue or reach out! 🚀

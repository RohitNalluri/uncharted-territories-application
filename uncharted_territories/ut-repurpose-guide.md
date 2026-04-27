# How to Use the UT Repurposing Skill

**For:** The Uncharted Territories team  
**What this is:** A Claude Code skill that transforms UT articles into platform-native content for Twitter/X, Substack Notes, and LinkedIn — in Tomas Pueyo's voice.

---

## Setup (One Time)

1. Install Claude Code if not already installed: `npm install -g @anthropic-ai/claude-code`
2. Place `ut-repurpose.md` in your Claude Code skills directory (`.claude/skills/` in your project root, or your global skills folder)
3. The skill has no external dependencies — the UT voice spec is hardcoded inside it. No additional context files needed.

---

## Usage

Open Claude Code in your terminal and run:

```
/skill ut-repurpose
```

Then paste a UT article URL:

```
https://www.uncharted-territories.com/p/your-article-slug
```

---

## What Happens

**Step 0 — Editorial Selection (you make the call)**

The skill reads the article and identifies 2–3 candidate ideas for amplification. It tells you which visual or data point it recommends leading with, and why. You confirm or override.

This is the step that makes the difference between content that converts and content that fills a feed. The America gif tweet went viral because the right idea was isolated and the right sentence was written around it. This step does that work explicitly.

**Steps 1–3 — Three platform outputs**

Once you confirm the angle:

- **Twitter thread:** 5–8 tweets. Counter-thesis first. Data second. Layered causal chain. One dedicated visual tweet. Reframe close. Link tweet last.
- **Substack Notes:** 3 Notes, each built around a single visual or data point. Not link drops — actual content optimised for the Notes feed.
- **LinkedIn post:** One post. The paradigm flip, fully developed for a professional audience. 1,200–1,800 characters.

**Output:** A single artifact with all three, plus production notes for the team (image formats, posting sequence, timing).

---

## The Design Decisions

**Why three platforms, not seven.**  
Your existing audience lives on Twitter, Substack Notes, and LinkedIn. WhatsApp, Instagram, Facebook, and YouTube require different production resources (images, video, localised audiences) that aren't the bottleneck right now. Depth on three beats coverage on seven.

**Why one angle, not the whole article.**  
Tomas identified this directly: the America gif thread worked because one gif + one sentence was isolated and published independently. The skill makes that editorial selection process explicit and repeatable. You choose the angle; the skill adapts it for each platform.

**Why Substack Notes are included as a dedicated channel.**  
UT's Notes currently function as link drops. Notes has a different social graph from the main Substack feed — it surfaces to readers who follow writers, not just subscribers. Three Notes per article, each built around a single visual or data point, turns Notes into a top-of-funnel discovery channel rather than a notification service. This is the most underleveraged distribution lever UT currently has.

**Why the voice spec is hardcoded.**  
The skill doesn't infer Tomas's voice from the article — it applies a locked spec derived from corpus analysis of nine UT articles. This prevents drift. Every output passes through the same voice constraints regardless of which article is being processed.

---

## Posting Sequence (Suggested)

1. Article publishes on Substack
2. Within 2 hours: Substack Note 1 (the Visual Anchor) — catches the initial notification wave
3. Same day: Twitter thread — links back to the live article
4. Next day: Substack Note 2 (Counter-Thesis) — surfaces to Notes followers who missed Day 1
5. 2–3 days later: LinkedIn post — longer shelf life on LinkedIn, benefits from initial article engagement data
6. 1 week later: Substack Note 3 (The Number) — re-surfaces the article as the week's news cycle shifts

---

## Feedback Loop

The skill improves with signal. After posting, note:
- Which tweet in the thread got the most engagement
- Whether the visual tweet outperformed the others (it usually will)
- Which Note format (Visual Anchor / Counter-Thesis / Number) drove the most click-throughs

Feed that back into the editorial selection step next time. The goal is a selection instinct that improves with each article — not a template that produces the same output every time.

---

*Built by Rohit Nalluri — April 2026*  
*For the Uncharted Territories team*

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code skill for transforming Uncharted Territories (UT) articles into platform-native social content — Twitter/X threads, Substack Notes, and LinkedIn posts — in Tomas Pueyo's editorial voice.

Built for the UT team by Rohit Nalluri, April 2026.

## Files

- `ut-repurpose.md` — the main skill. Contains the full voice spec, editorial selection logic (Step 0), and output templates for all three platforms.
- `ut-repurpose-guide.md` — usage guide for the UT team: setup, workflow, posting sequence, and feedback loop.

## How to run

```
/skill ut-repurpose
```

Then paste a UT article URL. The skill fetches the article, runs Step 0 editorial selection (presents 2–3 candidate angles for user confirmation), then generates all three platform outputs.

## What good output looks like

- Step 0 identifies the strongest visual and counter-thesis correctly
- Twitter thread opens with the claim, not context
- Substack Notes are 200–320 chars, each built around one visual or data point
- LinkedIn post opens with the paradigm flip in the first two lines
- Nothing sounds like a content marketer

## Skill architecture

The skill is self-contained — voice spec is hardcoded inside `ut-repurpose.md`, not inferred from articles. The four-step flow: **Step 0** (editorial selection, user confirms) → **Step 1** (Twitter thread) → **Step 2** (Substack Notes × 3) → **Step 3** (LinkedIn post) → **Step 4** (assembled output artifact with production notes).

## What to flag when testing

If Step 0 misses the strongest idea, note which candidate it chose vs. what you'd have chosen. That gap is the signal for tuning the voice spec.

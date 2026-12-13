---
name: founder-linkedin-system
description: "Set up and score a founder's or team's LinkedIn posting: baseline each person's typical post, set up a team of posters across departments, set a cadence, score drafts before they go out, and run an idea log so there's always something worth saying. Use for 'help me post more', 'should our team post on LinkedIn', employee advocacy, a LinkedIn content audit, or scoring a draft post."
---

# Founder LinkedIn System

> **Part of the [Product Marketing Toolkit](../../README.md).** Read `context/voice.md` and `context/positioning.md` first. Posts should sound like the person, not the brand, but they shouldn't contradict the positioning. Ask for each poster's recent post history (an export or copied reaction counts) before judging anything. Never invent engagement numbers.

In B2B, people get far more attention on LinkedIn than company pages do. Most teams know this and still run it like a brand channel: one page, a content calendar, and a founder who posts when they remember. This skill sets it up as a system: a few people posting steadily about things only they could write, measured against their own typical post.

## What this produces

1. **Baseline:** each person's typical post, and how it compares to an industry median you can cite.
2. **Setup plan:** who posts, how often, and on which days.
3. **Scored drafts:** each draft checked on format, topic, and the "only we could write this" test, with a fix for anything weak.
4. **Idea log:** a running list that keeps the cadence fed without filler.

## Process

### 1. Baseline the typical post

For each person, take their last 18 or more **original** posts (no reshares) that are at least 14 days old, so reactions have settled. Their typical post is the **geometric mean** of reactions on those posts. In Sheets or Excel: `=GEOMEAN(range)`. Leave out posts with zero reactions (`GEOMEAN` can't take a zero).

Use the geometric mean, not the average or the best post. A single post can swing well above or below typical by luck, and one viral post makes an average useless.

Compare to an industry median from a public benchmark, cited with its date (benchmarks update; see Credit). Then track the person against their own baseline, which matters more.

Fewer than 18 posts? Say the baseline is provisional and recompute after more posts.

### 2. Set up the team

- **At least four people** posting, from **at least three departments**, with the **CEO included**. Each voice reaches a different crowd, and several good-enough posters beat one great one.
- Each posts **at least monthly**; the target is steady, not heroic.
- The company page reshares the best team posts rather than competing with them.

For a solo founder, start with the founder alone and add people once the founder's habit holds for a month.

### 3. Set the cadence

- **Two to three posts a week** per active poster is the target.
- **Skip filler.** If there's nothing worth saying, skip the slot. A weak post tends to drag down the next one.
- Fixed days beat bursts. Rhythm builds the audience; a week of daily posts followed by silence doesn't.

### 4. Score each draft

Before a post goes out, check:

| Check | Stronger | Weaker |
|---|---|---|
| **Format** | Several images, then a single image | Text-only (the most common format, and among the weakest) |
| **Topic** | Personal stories, milestones and celebrations, hiring | Generic industry takes; plain product announcements |
| **Only we could write this** | A specific thing that happened to this person or team | Something any company in the category could post |
| **Claims** | Every number has a source the reader could find; ideas from others are credited | Unsourced stats; someone else's framework presented as your own |
| **Hook** | The first line makes a specific claim or tells a story | The first line is throat-clearing ("Excited to share…") |

Any post with a number in it gets a quick pass through `claims-proof-audit` first.

Give each draft a verdict: **post**, **fix** (with the fix), or **skip**. A generic industry take gets "fix": find the personal angle (what happened to us that made us think this?) or skip it.

### 5. Keep an idea log

- One running list per person: things learned, customer moments, mistakes, behind-the-scenes decisions.
- Two fixed slots a day to add to it, one in the morning and one in the evening, a few minutes each.
- Test ideas on a colleague: if it's new to them, it's probably worth posting.
- Review monthly which posts got saved and shared, not only which got reactions.

## Run brief

For an agent running this skill:

- **Objective:** a baseline, a posting setup, and drafts that score well.
- **Sources:** the poster's own post history, `context/voice.md`, a public benchmark cited with its date.
- **Constraints:** no invented engagement numbers; benchmark figures cited with source and date; drafts in the person's voice, not marketing voice.
- **Deliverable:** baseline table, setup plan, scored drafts.
- **Definition of done:** every poster has a baseline (or a provisional note), the setup names people, departments and days, and every draft has a post / fix / skip verdict.
- **Approval boundary:** the agent drafts and scores; the person posts. Never post on anyone's behalf.

## Guardrails

- Don't write posts that claim experiences the person didn't have. Ask for the story; don't invent it.
- Benchmarks are correlations from a curated set of companies. Use them for direction, not promises.
- Employee posting is voluntary. Make it easy; don't mandate quotas.

## Common failure

**Judging by the best post instead of the typical one.** One post goes viral and the team decides LinkedIn works, or no post matches it and they decide it doesn't. A person's best post can be many times their typical one, so it tells you almost nothing about whether the habit is working. Track the typical post over time and ignore the outliers in both directions.

## Credit

Built on [The B2B LinkedIn Playbook](https://www.productmarketfit.tech/p/the-b2b-linkedin-playbook-free-benchmark) by Sky Yang (Imagine AI) and Guillermo Flor in Product Market Fit, and on Imagine AI's [State of B2B LinkedIn benchmark](https://benchmark.useimagine.ai/research/state-of-b2b-linkedin) (CC BY 4.0; numbers are recomputed regularly, so cite them with a date). Imagine AI sells a content product, so it isn't a neutral source. The idea-log routine comes from Grant Lee (Gamma) via [the Gamma playbook](https://www.productmarketfit.tech/p/gamma-playbook-100m-arr-with-50-people). This skill is our own adaptation.

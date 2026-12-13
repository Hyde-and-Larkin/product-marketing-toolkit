---
name: funnel-break-finder
description: "Find the first broken number in a sales funnel and apply that stage's fix. Walks reached → connected → real conversation → booked → showed → closed, stops at the first number below target, and names the fix for that stage before anyone touches the later ones. Use when 'sales are down', 'reps have no urgency', 'we need more leads', 'our close rate is bad', or in a weekly sales review."
---

# Funnel Break Finder

> **Part of the [Product Marketing Toolkit](../../README.md).** Read `context/icp.md` and `context/objections.md` first. Ask for the funnel numbers for a recent, comparable period (the last four weeks is a good default). Don't estimate missing stages: mark them `[not tracked]`, because a missing stage is often where the break is hiding.

When sales drop, everyone has a theory: the leads are bad, the reps are lazy, the price is wrong. Most theories point at the end of the funnel because that's where the pain shows up. The break is often earlier. This skill walks the funnel in order and stops at the first number that's off, so the team fixes the cause instead of the symptom.

`gtm-motion-diagnostic` looks at the whole growth engine. This skill zooms in on the sales funnel inside it.

## What this produces

1. **The funnel table:** each stage's number, its target, and pass or fail.
2. **The first break:** the earliest stage below target.
3. **The fix** for that stage, and the single behavior or number to coach this week.
4. **What to leave alone** until the break is fixed.

## The stages

Use the version that matches how the team sells. Same logic either way.

| Stage | Phone or inbound version | Email or outbound version |
|---|---|---|
| **Reached** | Calls made or leads worked | Accounts or contacts sequenced |
| **Connected** | Pick-up rate | Reply rate |
| **Real conversation** | Calls that got past the opening | Replies that engage, not just "unsubscribe" |
| **Booked** | Meetings set | Meetings set |
| **Showed** | Show rate | Show rate |
| **Closed** | Close rate on shown meetings | Close rate on shown meetings |

## Process

### 1. Set targets

Use the team's own targets if they exist. If not, use the team's trailing average from a period when sales were healthy. Only use an outside benchmark if you can cite it, and say it's from someone else's business.

A brand-new funnel has no history. Work backward from the goal: if you need [n] closes a month, the close rate you expect gives the shown meetings you need, the show rate gives the bookings, and so on up the funnel. Label these targets **provisional** and replace them with real averages after four weeks.

### 2. Walk the funnel in order

Start at the top. Compare each stage's number to its target. **Stop at the first one below target.** That's the break. Later stages may look bad too, but they're downstream of the break, and their numbers will move once it's fixed.

### 3. Apply that stage's fix

| First broken stage | Usual cause | Fix to try first |
|---|---|---|
| **Reached** | Not enough activity | Schedule and protect selling time; check rep capacity before blaming effort |
| **Connected** | Wrong list or wrong timing | Clean the list; check it matches the ICP; test call or send times |
| **Real conversation** | The opening loses them | Rewrite the first 15 seconds or the first line; make it about their problem |
| **Booked** | Discovery too shallow, so no reason to meet | Dig past the first answer; get the gap in numbers (where they are, where they want to be, what's in the way) |
| **Showed** | Too long between booking and meeting, or weak qualification | Book sooner (same day if possible, within a few days at most); qualify before booking; send something useful before the call |
| **Closed** | Either the offer or the skill | Check whether shown prospects were qualified. If they were, compare the offer to what won deals said they needed. If the offer fits, it's skill: coach one part of the call |

### 4. Coach one thing

Pick one number and one behavior for the week. Changing the script, the list and the comp plan at once makes it impossible to tell what worked.

### 5. Re-walk next week

Re-run the walk with the new numbers. If the break moved downstream, fix the next one. If it didn't move, the fix was wrong. Try the next most likely cause for that stage.

## Run brief

For an agent running this skill:

- **Objective:** the first broken stage and the one fix to try this week.
- **Sources:** the team's funnel numbers for a recent period, their targets or a healthy-period baseline, `context/` files.
- **Constraints:** walk in order and stop at the first break; no estimated stage numbers; outside benchmarks only if cited.
- **Deliverable:** the funnel table, the break, the fix, and what to leave alone.
- **Definition of done:** every stage has a number or `[not tracked]`, one break is named, and one fix plus one coaching behavior are stated.
- **Approval boundary:** the agent diagnoses; the sales leader decides changes to people, comp or targets.

## Guardrails

- One break at a time. If the first two stages are both below target, fix the first.
- Small numbers swing. If a stage has fewer than about 20 events in the period, say the read is noisy and widen the window.
- A missing stage counts as a finding. If no one tracks show rate, tracking it is the first fix.

## Common failure

**Fixing the close when the break is upstream.** Close rate is the number everyone watches, so it gets the training, the new deck, and the discount. But if prospects arrive unqualified or days late, no amount of closing skill saves them. Walk the funnel from the top every time, even when the problem "obviously" sits at the end.

## Credit

The funnel walk and the stage fixes adapt Alex Hormozi's public sales training, as summarized by Guillermo Flor in [Product Market Fit](https://www.productmarketfit.tech/p/the-hormozi-sales-playbook-for-founders). We added an email and outbound version of the stages for B2B teams. This skill is our own adaptation.

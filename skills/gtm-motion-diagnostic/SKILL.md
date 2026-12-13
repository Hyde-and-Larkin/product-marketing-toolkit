---
name: gtm-motion-diagnostic
description: "Diagnose which growth engine a company runs (bottom-up, top-down, or hybrid), find the slowest stage between demand and close, run health checks on word of mouth, paid share and virality, and return the three fixes to make first and what not to do yet. Use when a founder asks 'why isn't growth working', 'should we hire sales', 'should we spend on ads', 'should we do a creator program', or when planning GTM for the next stage of revenue."
---

# GTM Motion Diagnostic

> **Part of the [Product Marketing Toolkit](../../README.md).** Read `context/company.md` and `context/icp.md` first. Then ask for the numbers below. If a number doesn't exist, don't estimate it. Mark it `[not tracked]` and make "start tracking it" one of the fixes. A diagnosis built on guessed conversion rates is worse than none.

When growth stalls, the usual answer is to spend more: more ads, a first sales hire, an agency. Spending speeds up whatever engine you already have, including a broken one. This skill finds which engine you run and where it's stuck before anyone buys more fuel.

## What this produces

A one-page diagnosis:

1. **Motion:** bottom-up, top-down, or hybrid, and the evidence for it.
2. **Bottleneck:** the slowest of the four stages, with its number.
3. **Health checks:** word of mouth, paid share, virality, each marked pass, warn, or fail.
4. **Three fixes, in order.** The first one fixes the bottleneck.
5. **Not yet:** the moves that are tempting now but wrong for this stage, and what would make them right.

## Inputs

- Revenue stage (ARR or run rate, roughly)
- Where new customers came from over the last 3–6 months, as a % by source: word of mouth or referral, organic search, content and social, paid, outbound, partners, events
- Conversion rate at each stage (see step 2)
- Team size by function: product and engineering, marketing, sales, success
- Optional: share of signups that invite a colleague, and how many of those convert

## Process

### 1. Name the motion

- **Bottom-up:** one person signs up and gets value alone, then their team or company pays. Most fast-growing AI products start here.
- **Top-down:** a buyer signs a contract before users touch the product. Usual for regulated, high-ticket, or system-wide products.
- **Hybrid:** bottom-up usage, then a sales team converts it into company contracts.

Decide from evidence, not ambition. If most revenue comes from contracts a person negotiated, it's top-down, whatever the website says.

### 2. Find the slowest stage

Break the path to revenue into four stages and get one conversion number for each:

| Stage | What it is | Example number |
|---|---|---|
| **Demand generation** | People who could buy learn you exist | Visitors or reached accounts per month |
| **Demand capture** | They raise a hand | Visitor → signup, or account → lead |
| **Conversion** | They get value and become a real prospect or active user | Signup → activated, or lead → qualified opportunity |
| **Close** | They pay | Activated → paid, or opportunity → won |

Compare each stage to its own past and, where you have one, to a benchmark you can cite. The slowest stage is the bottleneck. Fix it before you fund the stages around it: doubling demand into a broken conversion step doubles the waste.

### 3. Run the health checks

- **Word of mouth:** what share of new customers came from someone telling someone? If it's small and falling, the product or the first experience isn't strong enough yet. That's a product and onboarding fix, not a marketing one.
- **Paid share:** if paid acquisition brings more than about half of new users, treat it as a warning that the core engine isn't pulling its weight. Costs rise as cheap audiences run out.
- **Virality:** before anyone plans on viral growth, measure it. K-factor = invites sent per user × share of invites that convert. Below 1 means each user brings in less than one more. Sign-up friction (identity checks, approvals, long forms) keeps it low, so most products land below 1.
- **Skip what doesn't apply.** Virality rarely applies to top-down or services businesses, and paid share means little before there's any paid spend. Mark those checks `n/a` with the reason instead of forcing a verdict.

### 4. Apply stage guidance

| Stage | What works | Watch for |
|---|---|---|
| **$0–1M** | Start from an audience you already have. The founder sells or posts. Make the first customers pay. | Spending on channels before anyone pays |
| **$1–10M** | Make the product's output the ad (users share what it made). Test channels small and kill most of them. Hire GTM people from the customer's profession. | Scaling a channel off one good month |
| **$10–100M** | Turn what's working into a system (creators, community, partners). Buy ads only behind proven content. | Inbound you can't serve fast enough |

### 5. Check the sales-hire trigger

Hire sales when there's demand you can't serve, not to create demand. The clearest signal in a bottom-up company is a growing list of self-serve accounts with several active users each, where nobody is talking to the buyer. In a top-down company it's qualified opportunities waiting on founder time.

### 6. Write the diagnosis

Use the structure above. Three fixes, maximum, in order. The "not yet" list matters as much as the fixes: it stops the team spending on the wrong thing next quarter.

## Run brief

For an agent running this skill:

- **Objective:** the bottleneck stage and three ordered fixes.
- **Sources:** `context/` files and the numbers the user provides. Benchmarks only if cited with a source and date.
- **Constraints:** no estimated conversion rates; missing numbers are marked `[not tracked]`; your own synthesis is marked `[Inference]`.
- **Deliverable:** the one-page diagnosis.
- **Definition of done:** motion named with evidence, every stage has a number or a named gap, all three health checks have a verdict, fixes are ordered, and the "not yet" list is filled in.
- **Approval boundary:** the agent diagnoses and recommends; budget and hiring decisions stay with the founder.

## Guardrails

- One bottleneck. If two stages look equally bad, pick the earlier one in the funnel and say why.
- Don't benchmark against a famous company's numbers you can't source. Compare the company to its own past first.
- Separate product problems from marketing problems. Weak word of mouth usually means the first experience needs work, and no campaign fixes that.

## Common failure

**Recommending more spend when word of mouth is weak.** Paid looks like the fastest lever, and it'll move the top-line number for a quarter. But if people who sign up don't tell anyone, spend buys users the product can't keep, and cost per customer climbs each month. Fix the first experience until people bring others in, then pay to speed up an engine that already runs.

## Credit

Built on Guillermo Flor's teardowns in [Product Market Fit](https://www.productmarketfit.tech): the four-stage sales view and stage guidance from [The $100M GTM Playbook](https://www.productmarketfit.tech/p/the-100m-gtm-playbook), the word-of-mouth test and 50% paid cap from Grant Lee in [the Gamma playbook](https://www.productmarketfit.tech/p/gamma-playbook-100m-arr-with-50-people), and the K-factor warning from Nik Storonsky via [the Revolut piece](https://www.productmarketfit.tech/p/revoluts-rules-for-building-products). This skill is our own adaptation.

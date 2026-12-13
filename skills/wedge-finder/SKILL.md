---
name: wedge-finder
description: "Find the first job or segment to win: list the jobs customers want done, pick the first one the product can finish end to end, score it on volume, clear result, existing budget and daily pain, find the segment the market leaders serve last, and test whether the market is still open. Use for early positioning, a new product line, a crowded market, or questions like 'where do we start', 'who should we sell to first', 'what's our wedge', or 'is it too late to enter this market'."
---

# Wedge Finder

> **Part of the [Product Marketing Toolkit](../../README.md).** Read `context/company.md`, `context/icp.md`, and `context/competitors.md` first, plus any call notes, win/loss notes, or product capability list the user shares. If you don't know what the product can actually do today, ask. A wedge built on the roadmap isn't a wedge.

A wedge is the first job you win completely, for one kind of buyer, so you have somewhere to stand while you go after the rest. The usual mistake is picking the job that makes the best demo. The right one is usually duller: the first job the product can finish, start to end, that someone already pays to get done.

## What this produces

A one-page wedge recommendation:

1. **The wedge** in one sentence: "[Job] for [segment], because [reason]."
2. **Why this one:** the job score, the segment gap, the market-openness read.
3. **Evidence:** what's known, what's inferred, and what still needs a buyer conversation. Labeled separately.
4. **What it rules out:** the jobs and segments you're saying no to for now, and what would make you revisit them.
5. **Next test:** the cheapest way to prove or kill the wedge in the next two to four weeks.

## Inputs

- What the product can do today (not the roadmap)
- Who's bought or tried it, and what they used it for
- The competitors buyers mention, and who those competitors sell to
- Optional: 5–10 buyer conversations or call notes. Without them, the market-openness step is a guess, and the output says so.

## Process

### 1. List the jobs

Write down every job customers want the product to do, in their words. Aim for 8–15. "Automate our reporting" is a category; "rebuild the Monday pipeline report without anyone touching a spreadsheet" is a job.

### 2. Rank by what you can finish

For each job, mark:

- **Can the product finish it end to end today?** Yes / with help / no. "With help" means a person on your side does part of it (fine for a first customer, but say so).
- **How hard is it?** Low / medium / high.
- **Can the buyer verify the result easily?** If they can't tell whether it worked, they can't tell you're worth paying for.
  If the real result only shows up later (a launch that lands, a hire that works out), find the part they can check on delivery, and say how they'll judge the rest.

Sort: finishable first, then easy to verify, then low difficulty. The top of the list is your candidate pool. It often looks boring. That's normal: migrations, upgrades, backlogs and cleanup work nobody wants to do are good wedges because the buyer already knows what done looks like.

### 3. Score the top three to five on four traits

| Job | Volume | Clear result | Existing budget | Daily pain | Total |
|---|---|---|---|---|---|

Score each 1–3:

- **Volume:** does it happen often enough to matter? (Daily or weekly beats quarterly.)
- **Clear result:** is "done" obvious? (Solved or not, shipped or not.)
- **Existing budget:** is someone already paying people, an agency, or a tool to do it? You want to replace a line item, not create one.
- **Daily pain:** does someone feel it every day, or only at review time? For episodic jobs (a launch, an audit, a fundraise), score the **deadline** instead: is there a date that makes it urgent, and how often does that date come around?

A job that scores low on existing budget needs a much higher score elsewhere to win; creating a budget is a sales cycle of its own.

### 4. Find the segment the leaders serve last

Map who the market leaders sell to: size, industry, buyer title, price point. Then find a segment with:

- a **different job** (they need something adjacent the leaders treat as an edge case),
- a **different budget** (it comes from a different team or line item), and
- a **different workflow** (the leader's product fits awkwardly).

The best wedge segment is one the leaders could serve but keep putting off, because it's small to them and urgent to the buyer.

### 5. Test whether the market is open

Ask 5–10 buyers in the target segment: "Which tools have you looked at for this?" Then read the answers:

- **They know all the main competitors:** the market's formed. You're late unless the job or segment is genuinely different.
- **They know one or two, or none:** there's room.
- **One leader is far ahead on funding and distribution:** pick a different segment, or a job that leader ignores.

No buyer conversations yet? Use review sites, community threads, and "alternatives to" searches as a stand-in, label the result `[Inference]`, and make the buyer conversations the first item in "Next test."

### 6. Write the recommendation

Pick one wedge. Not two. State what it rules out and what would change your mind. Use the output structure above.

## Run brief

For an agent running this skill:

- **Objective:** one recommended wedge, with the evidence for and against it.
- **Sources:** `context/` files, the product's real capabilities, customer and call notes, public competitor information.
- **Constraints:** today's product only; every claim about buyers marked as sourced or `[Inference]`; no invented customer quotes.
- **Deliverable:** the one-page recommendation.
- **Definition of done:** one wedge named, four-trait score shown, openness read stated with its evidence level, and a concrete next test.
- **Approval boundary:** the agent recommends; the founder or product lead chooses. Don't rewrite positioning or `context/` files from the result without asking.

## Guardrails

- Don't pick on market size. A big market with a job you can't finish is a demo, not a wedge.
- One wedge. A list of three "wedges" is a positioning statement that hasn't made a choice.
- Separate what buyers said from what you inferred. The openness test is only as good as the conversations behind it.
- "With help" counts as finishable for the first few customers, not forever. Note what has to be automated before it scales.

## Common failure

**Picking the most impressive job instead of the first one you can finish.** The impressive job gets the launch video and the investor meeting. Then the pilots stall, because the product gets 80% of the way and the customer can't use 80% of a result. Start with the job the product can complete today, win it fully, and earn the right to the impressive one.

## Credit

Built on ideas from Guillermo Flor's teardowns in [Product Market Fit](https://www.productmarketfit.tech): the first end-to-end job from [Cognition](https://www.productmarketfit.tech/p/the-cognition-playbook-from-debunked), the four job traits from [Sierra](https://www.productmarketfit.tech/p/the-sierra-playbook-400m-arr-in-25), and the market-openness test from [Daytona](https://www.productmarketfit.tech/p/the-daytona-playbook-from-1m-to-100m). This skill is our own adaptation.

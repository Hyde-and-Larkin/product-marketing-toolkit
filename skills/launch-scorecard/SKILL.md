---
name: launch-scorecard
description: "Grade launches after they ship and decide which to scale, hold, or stop. Agrees one value number per launch before it ships, logs it monthly from T+30, ranks each launch against past launches at the same month, and applies thresholds set in advance. Use at a launch's 30-day review, for monthly launch reviews, when a team has shipped three or more launches and wants to know which ones worked, or for 'was this launch worth it', 'should we keep investing in this', or 'set success criteria before we ship'."
---

# Launch Scorecard

> **Part of the [Product Marketing Toolkit](../../README.md).** Read `context/company.md` first, plus any launch brief, past launch results, or readiness review the user shares. If the company's business model isn't clear, ask how it makes money before picking a number. Never invent results: if a month's value is missing, leave the cell as `[missing: what's needed]`.

Most launch reviews grade a launch against its own plan. The plan was a guess, so the grade is too. This skill grades each launch against your other launches at the same age, on one number you agreed before anyone saw results, and turns the grade into a decision.

`launch-readiness` gets you to launch day and through T+30. This skill picks up at T+30 and keeps going.

## What this produces

1. **A launch contract** (before launch): the one number, how it's attributed, and the thresholds. One short block per launch.
2. **A scorecard table** (monthly after launch):

| Launch | Tier | Month | Value | Percentile vs. past launches at this month | Pre-launch readiness | Decision |
|---|---|---|---|---|---|---|

3. **A decision note** for each launch that crossed a threshold this month: what happens next, who owns it, and what customers who depend on it keep.

## Before launch: write the contract

Do this before the launch ships. If the launch is already out, see "Already shipped?" below.

1. **Pick one number.** It's the value the launch creates, as close to gross profit as you can measure:
   - **Direct value:** what the launch earns on its own (revenue minus the cost to deliver it).
   - **Indirect value:** what it drives elsewhere: retention it adds, upgrades or spend it pulls into other products. A feature that earns nothing directly can still carry the business through indirect value.
   - Free or open-source launches have no direct value. Count the indirect value: the paid work, leads, or upgrades they bring in. That only works if your intake form or signup asks where people heard about you, so check that before launch.
   - If you can't measure profit yet, pick the closest leading number you can measure every month (paid conversions, activated accounts, expansion revenue) and write down why. Don't mix numbers across launches you want to compare.
2. **Write down the attribution method.** How will indirect value be counted? Holdout group, cohort comparison, or a fixed share agreed with finance. One sentence is enough. It has to be written before launch, because after launch every team will argue for the method that flatters them.
3. **Set the thresholds.** Default rule:
   - **Top quarter** of past launches at the same month: **scale.** More people, more distribution, next market.
   - **Bottom quarter:** **stop investing.** Move the team. Keep it running for customers who use it.
   - **Middle half:** **hold.** Review case by case; ask what would move it into the top quarter and whether that's cheaper than a new launch.
   - Fewer than three past launches? You can't rank yet. Set an absolute floor and ceiling instead (for example, "below [value] at month 3 means stop") and switch to percentiles once you have three.
4. **Record pre-launch readiness** if you ran a readiness review (the `launch-readiness` checklist or a scored audit). Over several launches this column tells you whether readiness predicts results. If your audit scores dimensions, record them by name so they line up launch to launch.
5. **Get it signed off.** Whoever decides on scale/stop agrees to the contract before launch. Paste it into the launch brief.

## After launch: score it every month

1. **Log the number** for each live launch at T+30 and then monthly. Same number, same method as the contract.
2. **Compare month N to month N.** A launch in its third month is compared to every past launch's third month, not to launches that have had a year to grow. Use the percentile rank (`PERCENTRANK.INC` in Sheets or Excel works).
3. **Apply the thresholds you wrote.** Not new ones.
4. **Don't rescue slow starts with people.** A launch that starts in the bottom quarter rarely climbs out. Adding headcount to fix it is the most expensive way to learn that. If you believe it's an exception, write down why and what would prove you wrong by next month.
5. **Stopping isn't shutting down.** Stop investing; keep it working for the customers who rely on it. Pulling a product people use costs trust you'll need for the next launch.
6. **Write the decision note** for anything that crossed a threshold.

## Already shipped?

If the launch is out and no contract exists, write one now, but mark it **post hoc** in the table and don't make a stop decision from it this month. Use the month you're in to agree the number and thresholds with the decision-maker, then score next month. The point is to remove the option of picking the threshold after seeing the result.

## Run brief

For an agent running this skill:

- **Objective:** a scale/hold/stop decision per launch, based on thresholds agreed before results.
- **Sources:** the launch contract, monthly values from the user's analytics or finance, past launch values, readiness scores if any.
- **Constraints:** one number per launch; same attribution method every month; no invented values.
- **Deliverable:** the scorecard table plus decision notes.
- **Definition of done:** every live launch has this month's value or a named gap, and every threshold crossing has a decision with an owner.
- **Approval boundary:** the agent recommends; a person decides to scale or stop. Never change a threshold without the person who signed the contract.

## Guardrails

- One number. A dashboard of twelve metrics lets every launch look good on one of them.
- Compare like with like. If tiers differ a lot in size, rank within tier.
- Fewer than three past launches means no percentiles. Say so instead of ranking against one data point.
- Label estimates. If indirect value is modeled rather than measured, mark the cell `[modeled]`.

## Common failure

**Setting the thresholds after the results come in.** It feels reasonable ("month one was holiday season, let's give it a lower bar"), and it makes the scorecard worthless: every launch passes the bar it was graded against. If a threshold really was wrong, change it for the *next* launch and leave this one graded on the contract it shipped with.

## Credit

The scale/stop-by-quartile approach and the direct-plus-indirect value number come from Revolut's product review process, as described by Nik Storonsky in his interview with John Collison and summarized by Guillermo Flor in [Product Market Fit](https://www.productmarketfit.tech/p/revoluts-rules-for-building-products). This skill is our own adaptation for product marketing teams.

# Worked example: gtm-motion-diagnostic on Gamma (around $100M ARR)

> **Part of the [Product Marketing Toolkit](../README.md).** Skill: [`gtm-motion-diagnostic`](../skills/gtm-motion-diagnostic/SKILL.md).

**What this is:** the GTM motion diagnostic run on Gamma, the AI presentation company, at the point it passed $100M ARR. It uses only what Gamma and its CEO have said in public, then checks the result against what Gamma's CEO later said he'd do differently.

**What this isn't:** a diagnosis with Gamma's internal numbers. Most stage conversion rates aren't public, so they're marked `[not tracked publicly]`, exactly as the skill says to mark a number you don't have. Gamma didn't review this.

Sources are linked inline. Anything not linked is `[Inference]` or `[Recommendation]`.

---

## Inputs

| Input | What's public |
|---|---|
| Revenue stage | Passed $100M ARR profitably, with about 50 people, after raising $23M ([Product Market Fit](https://www.productmarketfit.tech/p/gamma-playbook-100m-arr-with-50-people); [SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). $50M ARR in 2024 ([GTMnow](https://gtmnow.com/how-gamma-grew-to-100m-arr-and-a-2-1b-valuation/)). |
| Users and payers | 50M users and 600,000 paying subscribers, about $167 a year per paying customer ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)) |
| Where customers came from | Word of mouth was the main driver, with "zero marketing spend, zero sales" during the viral surge ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). A creator program with a $20K monthly budget, and paid ads capped at 50% of growth ([Product Market Fit](https://www.productmarketfit.tech/p/gamma-playbook-100m-arr-with-50-people)). The source mix as percentages is `[not tracked publicly]`. |
| Team by function | About 50 people. A third of the early team were designers ([GTMnow](https://gtmnow.com/how-gamma-grew-to-100m-arr-and-a-2-1b-valuation/)). No sales team until inbound forced one ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). |
| Invites and virality | Every deck is made to be shared, and shared decks bring in new users ([GTMnow](https://gtmnow.com/how-gamma-grew-to-100m-arr-and-a-2-1b-valuation/)). K-factor is `[not tracked publicly]`. |

---

## 1. Motion

**Bottom-up.** One person makes a deck alone, gets value, and pays. That's about $167 a year, which is an individual's card, not a contract. Teams arrived later, as inbound purchase requests ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). That pattern of individual use followed by companies wanting in is where a bottom-up company turns into a hybrid one.

## 2. Find the slowest stage

| Stage | Number | Read |
|---|---|---|
| Demand generation | 50M users; signups went from 5,000 to 50,000 a day after the relaunch ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)) | Not the bottleneck |
| Demand capture | `[not tracked publicly]` | No read |
| Conversion (signup → activated) | Before the AI rebuild, about 95% dropped off before their first "aha" moment ([GTMnow](https://gtmnow.com/how-gamma-grew-to-100m-arr-and-a-2-1b-valuation/)). The current figure is `[not tracked publicly]`. | It was the bottleneck in 2022. The rebuild fixed enough of it to unlock growth `[Inference]`. |
| Close (individual) | 600K paying of 50M users, about 1.2% (derived from the two SaaStr figures) | No cited benchmark, so no verdict. The skill says to compare to the company's own past first. |
| Close (team and company) | Team purchase requests piled up until they were "embarrassing" ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). The count is `[not tracked publicly]`. | **The bottleneck** `[Inference]` |

**Bottleneck: closing team and company deals.** Demand for team plans was already there, and nobody was assigned to close it. The skill's rule is one bottleneck, the earliest stage if two look equally bad. Activation is a candidate, but the only public number for it predates the rebuild. The team-close problem is the one the CEO describes in the present tense.

## 3. Health checks

| Check | Verdict | Evidence |
|---|---|---|
| Word of mouth | **Pass** | The CEO calls it "the only channel that amplifies every other channel." There was no marketing spend during the surge ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). |
| Paid share | **Warn, by design** | Paid was capped at 50% of growth ([Product Market Fit](https://www.productmarketfit.tech/p/gamma-playbook-100m-arr-with-50-people)). That sits right at the skill's warning line, but it's a ceiling Gamma chose, not a sign that paid is carrying the company. Keep the cap. |
| Virality | **`[not tracked publicly]`** | A sharing loop exists, but there's no K-factor. Measure it before planning on it. |

## 4. Stage guidance

At $10–100M the skill says to turn what's working into a system, and to watch for "inbound you can't serve fast enough." Gamma did the first part: the creator program has a budget and is managed through a funnel ([GTMnow](https://gtmnow.com/how-gamma-grew-to-100m-arr-and-a-2-1b-valuation/)). The second part is the warning that came true.

## 5. Sales-hire trigger

The skill's clearest signal for a bottom-up company is "a growing list of self-serve accounts with several active users each, where nobody is talking to the buyer." Inbound team purchase requests with no one owning them are that signal, said out loud. **The trigger has fired.**

## 6. The diagnosis

**Motion:** bottom-up, turning hybrid.
**Bottleneck:** closing team and company deals.

**Three fixes, in order** `[Recommendation]`:

1. **Put a named person on team inbound now.** Sort accounts by number of active users on the same email domain, and call the buyer at the top 100. This is the sales hire. Hire someone who used to be a customer's designer or marketer, not an enterprise seller.
2. **Make team pricing and billing self-serve before the next spike.** Gamma lost about two weeks fixing pricing in the middle of a surge ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). A team plan someone can buy without talking to anyone also serves the long tail that sales won't reach.
3. **Instrument the share loop.** Track deck views per created deck, viewer-to-signup rate, and the K-factor. If you plan to keep paid at or under half of growth, you need to know how much of the other half the loop produces.

**Not yet:**

- **Cold outbound to enterprises.** There's unserved warm demand. Revisit once named accounts stop growing on their own.
- **Raising paid above 50%.** Word of mouth is working. Spending more would buy users at a rising cost for a quarter of top-line growth.
- **A big enterprise feature push before talking to the buyers.** The first 100 calls will tell you which of SSO, admin controls, or brand locking actually blocks purchases.

---

## Check against what happened

- **Sales came late, and the CEO says so.** Grant Lee described hiring sales only once team requests got "embarrassing," and said: "We've always for better or worse been sort of reacting… I would advise maybe not do that" ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). That's fix 1, arrived at after the fact.
- **The 600,000 subscribers weren't yet being worked for expansion** ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). This supports the bottleneck call.
- **Enterprise is served with "forward deployed designers"** ([SaaStr](https://www.saastr.com/gammas-ceo-why-getting-to-100m-arr-without-a-sales-team-worked-and-why-it-was-a-mistake/)). That matches the skill's advice to hire GTM people from the customer's profession.

What the skill would have missed `[Inference]`: the diagnostic treats a missing sales team as a gap. For Gamma, staying at about 50 people is part of how it got to $100M profitably. A real recommendation would need to cost the hire against that, which the skill doesn't prompt you to do.

## What this example teaches

- **A healthy company still has a bottleneck.** Here it isn't demand. It's money already asking to be taken.
- **`[not tracked]` is an answer.** Four of the inputs aren't public, and the diagnosis still lands, because the one stage that matters has a direct quote behind it.
- **Paid share near 50% can be a choice rather than a symptom.** Read the health checks together with the company's intent, not as a pass/fail grid.

# Worked example: wedge-finder on Cursor (as of 2023)

> **Part of the [Product Marketing Toolkit](../README.md).** Skill: [`wedge-finder`](../skills/wedge-finder/SKILL.md).

**What this is:** the wedge-finder skill run backwards. We put ourselves in Cursor's first year (it launched in March 2023), use only facts that are public now, and ask what the skill would have recommended. Then we check that against what actually happened.

**What this isn't:** an account of how Cursor's team decided anything. Nobody at Cursor reviewed this. We had no buyer conversations, so every claim about buyers is labeled, and the openness test uses public proxies.

Sources are linked inline. Anything not linked is `[Inference]` or `[Recommendation]`.

---

## Inputs

| Input | What we used |
|---|---|
| What the product can do today | A fork of VS Code with AI built in. It launched in March 2023 and added inline commands and chat in late 2023 ([Contrary Research](https://research.contrary.com/company/anysphere)). |
| Who's tried it | Individual developers and small teams, including freelancers and early-stage startups. About 30K daily active users by the end of 2023 ([Contrary Research](https://research.contrary.com/company/anysphere)). |
| Competitors buyers mention | GitHub Copilot. It was available to all developers from June 2022 ([Contrary Research](https://research.contrary.com/company/anysphere)), and had 1.3M paid subscribers and 50,000 business customers by January 2024 ([CIO Dive](https://www.ciodive.com/news/github-copilot-subscriber-count-revenue-growth/706201/)). |
| Buyer conversations | None. The openness read is `[Inference]` from public proxies. |

---

## Step 1. List the jobs

The developer jobs an AI code tool could take on in 2023, written as jobs rather than categories `[Inference]`:

1. Finish the line or block I'm typing.
2. Make the obvious next edit somewhere else in the file once I've changed one thing.
3. Answer "where is this handled?" across a codebase I didn't write.
4. Rewrite this selected function the way I describe it.
5. Write the tests for this file.
6. Explain this error and fix it.
7. Migrate this code to a new library or API version.
8. Review my pull request before a teammate does.
9. Build a whole feature from a ticket, end to end.
10. Write the docs for this module.

## Step 2. Rank by what you can finish

| Job | Finishes end to end today? | Difficulty | Can the buyer verify it on the spot? |
|---|---|---|---|
| 1. Finish the line | Yes (Copilot already does) | Low | Yes: accept or reject |
| 2. Next edit elsewhere | Yes, if you control the editor | Medium | Yes: accept or reject |
| 4. Rewrite selection | Yes | Medium | Yes: read the diff |
| 3. Codebase Q&A | With help (the developer still checks) | Medium | Mostly |
| 6. Explain and fix error | With help | Medium | Yes: does it run? |
| 5. Write tests | With help | Medium | Partly |
| 7. Migrations | No, not across a repo in 2023 | High | Yes |
| 9. Feature from ticket | No | High | Slowly |

`[Inference]` The 2023 models could finish short, local edits that a developer could check right away. Anything that spans a repo or takes many steps lands in "with help" or "no". Job 9 is the one that makes the best demo, and that's exactly the trap the skill's Common failure section warns about.

## Step 3. Score the top candidates

| Job | Volume | Clear result | Existing budget | Daily pain | Total |
|---|---|---|---|---|---|
| 1. Finish the line | 3 | 3 | 3 | 2 | **11** |
| 2. Next edit elsewhere | 3 | 3 | 2 | 3 | **11** |
| 4. Rewrite selection | 3 | 3 | 2 | 2 | **10** |
| 3. Codebase Q&A | 2 | 2 | 2 | 3 | **9** |
| 6. Explain and fix error | 2 | 3 | 1 | 3 | **9** |

How we scored it `[Inference]`:

- **Existing budget:** job 1 gets a 3 because people were already paying for exactly this job. Copilot's paid subscriber count shows that. Jobs 2 and 4 get a 2: the budget line exists (a developer's own AI tool), but nobody was paying for these jobs specifically yet.
- **Daily pain:** job 2 gets a 3. Making the same small change in six places is tedious and happens all day. Job 1 gets a 2 because it was already solved well enough.

Jobs 1 and 2 tie. The tiebreak is the market read in steps 4 and 5.

## Step 4. Find the segment the leaders serve last

| | GitHub Copilot (the leader) |
|---|---|
| Sold to | Individuals at $10/month and businesses through GitHub. Copilot Business had 50,000 business customers by January 2024 ([CIO Dive](https://www.ciodive.com/news/github-copilot-subscriber-count-revenue-growth/706201/)). |
| Form | A plugin inside other editors ([Sacra](https://sacra.com/research/cursor-at-65m-arr/)) |
| Distribution | GitHub, plus Microsoft bundling ([Contrary Research](https://research.contrary.com/company/anysphere)) |

Checked against the skill's three tests `[Inference]`:

- **Different job:** yes. A plugin can suggest text where the cursor is, but it has trouble acting across the editor. Cursor's team said the Copilot experience "had not changed" even as the models got better ([Lex Fridman #447](https://lexfridman.com/cursor-team-transcript/)).
- **Different budget:** partly. Individual developers paying with their own card, or a five-person startup with no procurement, never go through Microsoft's enterprise bundle.
- **Different workflow:** yes. Developers who switch editors to get a better tool are a group a plugin vendor can't reach by shipping a better plugin.

**Segment:** individual developers and small startup teams who pick their own tools, care about speed more than procurement, and will switch editors for a clear daily gain. To Microsoft, each of them is small. To the developer, the gain is urgent.

## Step 5. Test whether the market is open

With no buyer conversations, the proxy read `[Inference]` is that developers knew one tool: Copilot. That's the "one leader far ahead on funding and distribution" case. The skill's rule for it: **pick a different segment, or a job that leader ignores.**

That decides the tie in step 3. Job 1 is the leader's job. Job 2 needs control of the whole editor, so a plugin-shaped leader is set up to ignore it.

## Step 6. The recommendation

> **The wedge:** predict the next edit, not just the next line, for individual developers and small teams who choose their own editor, because it's a daily, instantly checkable job that a plugin-shaped leader can't match without rebuilding its product.

- **Why this one:** it scores 11 on the four traits, ties for top, and is the only top job the leader's form factor is bad at. It also gives a reason to switch editors that a feature list doesn't.
- **Evidence:** the facts on Copilot's scale and plugin form are sourced. The claims about buyers (that they'd switch editors, and that next-edit pain matters to them daily) are `[Inference]` with no conversations behind them.
- **What it rules out for now:** enterprise sales, which means competing with Microsoft's bundle. Agentic "build the feature" work, which the product can't finish yet. Revisit enterprise once a lot of individual users are working inside companies. Revisit agents when the models can finish a multi-file change.
- **Next test** `[Recommendation]`: put the editor in front of 20 developers who already pay for Copilot. Track two numbers for two weeks: next-edit accept rate, and whether they're still in the editor on day 14. Ask the step 5 question ("what have you tried for this?") in each onboarding call to replace the proxy read with a real one.

---

## Check against what happened

Where the recommendation held up:

- **The job:** the Cursor team describes Tab as "eliminating the low entropy actions you take inside the editor": "you just press Tab, it would go 18 lines down and then show you the next edit" ([Lex Fridman #447](https://lexfridman.com/cursor-team-transcript/)). That's job 2.
- **The form:** they forked VS Code rather than ship a plugin, and said the decision to build an editor "seemed kind of self-evident" ([Lex Fridman #447](https://lexfridman.com/cursor-team-transcript/); [Contrary Research](https://research.contrary.com/company/anysphere)).
- **The segment:** early users were individual developers and small teams ([Contrary Research](https://research.contrary.com/company/anysphere)).
- **Ruling out enterprise early:** Cursor started building an enterprise sales team only in February 2025, after passing $100M ARR in January 2025 ([Contrary Research](https://research.contrary.com/company/anysphere)). That fits the "revisit when individual users are inside companies" trigger.

What the skill would have missed `[Inference]`:

- **Model choice as part of the wedge.** Solo developers reportedly valued "support for a large and customizable selection of language models" ([Contrary Research](https://research.contrary.com/company/anysphere)). The four-trait score doesn't capture a reason like that, which comes from the buyer's ability to choose rather than from the job.
- **Chat and codebase Q&A.** These shipped in 2023 alongside the editor. A strict "one wedge" read would have held them back. In practice they were cheap once you owned the editor, and they helped people decide to switch.

## What a person would change before shipping this

If this were a live recommendation rather than a look back:

1. **Replace the openness proxy with 5–10 real conversations.** The whole tiebreak rests on "developers only know Copilot". Prove that before betting the product's form factor on it.
2. **Price the switching cost.** The wedge asks people to change editors, which a plugin doesn't. The next test has to measure day-14 retention, not just first-day delight.
3. **Write down the revisit triggers as numbers,** such as "N paying users at companies with 100+ engineers". That way the enterprise decision happens on purpose instead of by inbound volume.

## What this example teaches

- **A tie on the four traits gets settled by the market read, not by preference.** Step 5 did real work here.
- **"A job the leader ignores" can come from the shape of the leader's product, not from its strategy.** Copilot didn't skip next-edit prediction on purpose. Being a plugin made it hard.
- **The most impressive job (build a feature from a ticket) was the wrong wedge in 2023.** It became a fair second act once the models could finish it.

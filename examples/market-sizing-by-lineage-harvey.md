# Worked example: market-sizing-by-lineage on Harvey (legal AI)

> **Part of the [Product Marketing Toolkit](../README.md).** Skill: [`market-sizing-by-lineage`](../skills/market-sizing-by-lineage/SKILL.md).

**What this is:** the lineage slide that a legal AI company like Harvey could put in a deck. "AI for legal work" has no clean TAM, so instead the slide shows the earlier ways lawyers met the same need, how big each got, and who won. Every figure is from a filing, a regulator, or a labeled analyst estimate.

**What this isn't:** Harvey's actual deck, or a valuation view. Harvey didn't review this.

Sources are linked inline. Anything not linked is `[Inference]` or `[Recommendation]`.

---

## 1. The underlying need

> Lawyers need to find what matters in a mountain of text, and turn it into advice, without reading all of it themselves.

Test from the skill: can you say it without naming the product? Yes. Nothing in it says AI.

## 2. The ancestors

Every earlier category that met this need, in order:

1. **Printed case reporters and digests** (from the 1870s): someone else reads every decision and indexes it.
2. **Online legal research** (Lexis from 1973, Westlaw from 1975): the same index, searchable.
3. **E-discovery and technology-assisted review** (2000s onward): find the relevant documents in a client's own millions of pages.
4. **AI legal research tools before LLMs**, such as ROSS Intelligence (2014–2021). A failed attempt, kept on the line on purpose (see step 6).

The clean line for the slide is 1 → 2 → 3, with the failure in the speaker notes.

## 3. Sizes, with sources

| Ancestor | Size | Year | Winner | Measure | Source |
|---|---|---|---|---|---|
| Printed case law | ~$700M US legal publishing sales; Thomson paid $3.4B for West | 1995 sales; 1996 deal | West Publishing, "the largest publisher of enhanced primary law materials" in the US | Company revenue | [US DOJ, 1996](https://www.justice.gov/archive/atr/public/press_releases/1996/0693.htm) |
| Online legal research | $2,922M (Thomson Reuters Legal Professionals) + £1,899m (RELX Legal) | 2024 | Westlaw and LexisNexis, a duopoly | Segment revenue. Both segments include more than research. | [Thomson Reuters FY2024](https://www.thomsonreuters.com/en/press-releases/2025/february/thomson-reuters-reports-fourth-quarter-and-full-year-2024-results); [RELX 2024 results](https://www.sec.gov/Archives/edgar/data/929869/000092986925000025/tmb-20250213xex99d1.htm) |
| E-discovery | $16.89B worldwide software and services spend, forecast to reach $25.11B by 2029 | 2024 | **No single winner.** Fragmented across software and services. | Total market spend (an analyst estimate, not revenue) | [ComplexDiscovery](https://complexdiscovery.com/complete-look-complexdiscoverys-2024-2029-ediscovery-market-size-mashup/) |
| **AI legal work (next ring)** | ~$195M ARR (Harvey) | 2025 | Not yet decided | ARR (an analyst estimate) | [Sacra](https://sacra.com/research/harvey-at-195m-arr/) |

E-discovery has no single winner. The skill says to name whoever captured most of the value. We couldn't find a sourced leader share, so the slide says `[sourced leader share, source, year]` and labels the box "fragmented". It doesn't pick a favorite.

## 4. Why now

GPT-class models can read and write legal text well enough for a lawyer to review the output instead of producing it. That wasn't true for ROSS in 2014–2020, which ran on earlier technology. A&O rolled Harvey out to "more than 3,500 of A&O's lawyers across 43 offices" in February 2023 for contract analysis, due diligence, litigation and regulatory work, with output reviewed by a lawyer ([A&O Shearman](https://www.aoshearman.com/en/news/ao-announces-exclusive-launch-partnership-with-harvey)). That was the first sign a top firm would trust the new ring.

## 5. The slide

```
 PRINTED CASE LAW      ONLINE RESEARCH          E-DISCOVERY             AI LEGAL WORK
 1870s →               1973 →                   2000s →                 2023 →
 West: ~$700M US       TR Legal $2.9B +         $16.9B spend¹           [ next ring ]
 sales (1995); sold    RELX Legal £1.9B         (fragmented)            Harvey ~$195M
 for $3.4B (1996)      (2024)                                           ARR (2025)²

 If we win, we look like Westlaw did for printed case law.

 Sources: US DOJ 1996; Thomson Reuters FY2024; RELX 2024 results;
 ¹ComplexDiscovery 2024, software + services spend, analyst estimate;
 ²Sacra 2025 estimate.
 Measures differ: company revenue (boxes 1–2), market spend (box 3).
```

**Speaker notes:**

- **Printed case law:** for a century, the product was "someone read every case so you don't have to." The company that did it best sold for $3.4B.
- **Online research:** the same promise, searchable. It became a two-company market that still brings in billions a year.
- **E-discovery:** the same job, pointed at the client's own documents instead of the law. It's larger again, and no one owns it.
- **The next ring:** for the first time, software can do the reading and the first draft. We're the next step in a line that's already proven, not a new category asking to be believed.
- **Strongest objection:** "Westlaw and Lexis will just add AI." Answer `[Inference]`: they are. Thomson Reuters sued ROSS out of existence in 2020 ([LawSites](https://www.lawnext.com/2020/12/legal-research-company-ross-to-shut-down-under-pressure-of-thomson-reuters-lawsuit.html)), which shows how seriously the incumbents defend their ground. The case for the next ring is that its work product is the draft, not the search result, and the incumbents' revenue comes from the search.

## 6. Skeptic test

- **Are these real ancestors?** Printed and online research, yes: same need, same buyer. E-discovery is the one a skeptic would push on, since it's mostly litigation spend. Keep it, because it shows that firms pay for "find what matters in a pile of text" beyond research. If the audience is transactional lawyers, drop it.
- **Are the measures consistent?** No. Boxes 1–2 are company revenue, box 3 is total market spend, and the last box is ARR. The slide says so in the footnote. Don't add them up.
- **Is an obvious failure missing?** ROSS. It's in the notes with the reason this time is different: the technology, plus evidence that a top firm rolled it out firm-wide.
- **Is anything stale?** The West figures are from 1995–96 on purpose: they show the winner of that ring at its peak.

---

## What this example teaches

- **A fragmented ancestor still belongs on the line,** but don't name a winner you can't source. Write "fragmented" and leave the placeholder.
- **Mixed measures are fine if the slide admits it.** Hiding the difference is what loses the room.
- **Put the failed ancestor in the notes, with the reason this time is different.** The skeptic already knows about ROSS. Raising it first is stronger than being asked.
- **The one-liner borrows a real winner's arc, not a famous company's size.** "Westlaw for printed case law" is the same need done a newer way. "The Salesforce of law" wouldn't be.

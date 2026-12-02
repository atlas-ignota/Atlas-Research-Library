---
type: source
kind: paper
title: "Earmarked Funding and the Control–Performance Trade-Off in International Development Organizations"
author: ["Heinzel, Mirko", "Cormier, Ben", "Reinsberg, Bernhard"]
issued: 2023
publisher: "International Organization"
link: "https://doi.org/10.1017/S0020818323000085"
doi: "10.1017/S0020818323000085"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI policy and governance", "The field"]
topics: ["Design and performance of international organisations"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Earmarked Funding and the Control–Performance Trade-Off in International Development Organizations

**Provenance.**
- A peer-reviewed research note in *International Organization* 77 (Spring 2023), pp. 475–95. It was received 17 August 2022 and accepted 10 March 2023. It is open access under CC BY 4.0.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the full published PDF from Cambridge Core with `fetch-source`. The importer read the main text, Tables 1–3, the robustness section, the conclusion, the funding statement and the author notes. The online appendix (Tables A1–A16) was not read.
- The importer checked all 21 quotes in this note against that text; all are verbatim. The draft's five quotes held.
- Corrections and changes:
  - The draft said the World Bank outcome was rated on "project design and supervision". In fact that rating applies to the four other organizations. For the World Bank the paper uses the Independent Evaluation Group's rating of Bank performance.
  - `issued` follows `bib` (2023).

**Who is behind it.**
- Mirko Heinzel (University of Glasgow and LSE), Ben Cormier (University of Strathclyde) and Bernhard Reinsberg (University of Glasgow). They are political scientists who study aid and international-organization funding.
- Funding: "Funding by UK Research and Innovation under grant number MR/V0222148/1 is gratefully acknowledged" (as printed; the companion UNDP paper by Heinzel and Reinsberg gives the grant as MR/V022148/1). No competing-interest statement was seen. Replication files are on Harvard Dataverse.
- The acknowledgments thank Timon Forster, Thomas Sommerer and Theresa Squatrito, authors of other notes in this batch. These papers come from one research community.

## Facts

- **Sample.** The authors use "data on 7,571 projects implemented between 1990 and 2020 by five IDOs": the World Bank, AfDB, ADB, CDB and IFAD (Research Design, p. 482). The earmarking indicator is "coded 1 if a project was at least partly funded by earmarked contributions" (p. 483), so partly earmarked projects count as earmarked. ^f1
- **What "performance" means for the World Bank.** Of three IEG rating categories, the authors use "whether the World Bank performed its functions effectively", rated 1–6 (p. 483). They do not use whether projects achieved their objectives. For the other four organizations they use evaluators' ratings of project design and implementation supervision, rescaled to 1–6 (p. 483). They acknowledge: "One limitation of this approach is that we cannot make objective judgments of World Bank performance, and other actors might have different assessments" (p. 482). ^f2
- **Size of the effect.** "World Bank performance for earmarked projects is on average 0.06 lower than for core-funded projects" on the six-point scale (p. 485; OLS coefficients −0.0731 and −0.0662, Table 1). The two-stage least-squares (IV) coefficients are much larger, −0.4546 and −0.4710 (Table 1). The authors note this "size difference between the instrumental variable and the OLS coefficients" (p. 489). ^f3
- **The instrument.** The instrument is "the share of approved earmarked projects in a loan type in the same year". The first-stage F-statistic "is 101.144 in the fully specified model 4" (p. 485). Excludability is argued by controlling for average Bank performance in other projects of the same loan type and year (p. 485). A Conley et al. sensitivity test finds the "performance models are robust unless a confounder is responsible for 15 percent of the effect of earmarking on World Bank performance and 6 percent of the effect of earmarking on cost-effectiveness" (p. 489). ^f4
- **Supervision costs.** The models "predict that earmarked projects are around 1.5 times as expensive as core-funded projects" to supervise (p. 486, Table 2). The cost data cover "3,086 projects approved between 1990 and 2015" in the research design (p. 483). The results section and Table 2 say "up to 3,093 projects" (p. 486). The two counts are not reconciled in the text. ^f5
- **Across organizations.** The coefficients are negative for four of five organizations, but "they attain statistical significance at conventional thresholds in models on the AfDB and World Bank only". CDB has 14 observations, and IFAD's coefficient is positive but not significant (p. 487, Table 3). ^f6
- **Robustness limits the authors report.**
  - Results hold for design and supervision ratings, "However, they do not hold for project outcomes" (p. 488).
  - With binary success codings, the earmarking coefficient loses significance when moderately satisfactory ratings count as success (pp. 488–489). ^f7
- **Scale of earmarking.** Earmarking "skyrocketed to approximately 50 percent of IDO funding by 2020", and "earmarked funds mainly add to core funding rather than replacing it" (p. 479; Figure 1, OECD data). ^f8

## Views

- **Heinzel, Cormier and Reinsberg: donors trade performance for control.** Earmarking adds reporting and control demands that divert staff from project design and supervision. "Donors seeking value for money may consider allocating more money to core funds rather than to earmarked funds" (Abstract). They point out that "two donor countries, Sweden and Belgium, have already developed policies limiting the use of earmarked funding as much as possible" (p. 491). ^v1
- **The authors: the true cost may be larger.** Organization-wide inefficiencies are hard to observe, which "leads us to suspect we underestimate the effect of earmarking" (p. 490). ^v2
- **The authors: the verdict depends on additionality.** Whether the costs are acceptable depends on "whether earmarked funding is a necessary mechanism for expanding the scarce IDO resource base, or if the rise of earmarked funds substitutes for what could have been an increase in contributions to core resources" (p. 491). ^v3

## Summary

Since 1990, donors have shifted a large part of their multilateral aid into earmarked funds, money restricted to particular sectors, countries or projects. The authors argue that earmarking lets donors keep control while still using an international organization's expertise. The cost is extra reporting and supervision that drags on performance.

They test this on 7,571 projects from five development organizations, with the World Bank as the main case:
- **Ratings.** Projects with any earmarked trust-fund money get slightly lower evaluator ratings of the Bank's own performance.
- **Costs.** They cost about 1.5 times as much to supervise.
- **Instrument.** The authors also estimate the rating effect with an instrumental variable: how common earmarking is within a loan type in the same year. This gives a much larger effect, which they defend with sensitivity analyses.

Across the other four organizations the direction is mostly the same, but only the African Development Bank result is statistically significant.

The findings are about process quality and cost rather than results on the ground. The authors report that the rating effect does not hold for project outcome ratings. The paper is a well-identified example of a general design question: how much control a funder should attach to money given to an implementing organization, and what that control costs. It applies to the funding design of an international AI body, and by analogy to restricted grants in the AI-safety field. The authors stress one caveat: if earmarked money is additional (money donors would not otherwise give), its lower efficiency may still be worth it.

## Key numbers

- 7,571 projects, five organizations, 1990–2020 (p. 482).
- World Bank performance: OLS −0.0731 and −0.0662 (n = 6,246); 2SLS −0.4546 and −0.4710 (n = 6,219) on a 1–6 scale (Table 1).
- First-stage F = 101.144 (p. 485).
- Oster bounds: a confounder would need to explain 33% (performance) or 46% (costs) of the variation explained by the controls (pp. 486–487).
- Supervision costs about 1.5 times as high; data for 3,086 projects (p. 483) or up to 3,093 (p. 486).
- Organization-specific n: ADB 832, AfDB 179, CDB 14, IFAD 251, World Bank 6,246 (Table 3).
- Earmarking about 50% of IDO funding by 2020 (p. 479).

## Methods and limits

- **Process, not results.** The outcome is an internal evaluator's rating of the organization's own performance, not development results. The effect does not hold for outcome ratings (^f7).
- **Coarse treatment.** The binary indicator counts any partial earmarking as treatment (^f1).
- **IV gap.** The IV estimate is about six times the OLS estimate. Excludability rests on an argued control, not a test (^f3, ^f4).
- **Generalisation.** Outside the World Bank, only one organization's estimate is significant, and samples are small (^f6).
- **Sample counts.** The two supervision-cost sample counts differ (^f5).

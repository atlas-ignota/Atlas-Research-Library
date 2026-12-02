---
type: source
kind: paper
title: "The Effects of Prize Structures on Innovative Performance"
author: ["Zivin, Joshua Graff", "Lyons, Elizabeth"]
issued: 2021-05-01
publisher: "AEA Papers and Proceedings"
link: "http://dx.doi.org/10.1257/pandp.20211119"
doi: "10.1257/pandp.20211119"
accessed: 2026-10-12
tier: 2
areas: ["The field"]
topics: ["Research challenges and experimental institutions"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Effects of Prize Structures on Innovative Performance

**Provenance.**
- Published in AEA Papers and Proceedings (May 2021). Earlier versions: NBER Working Paper 26737 (February 2020; `https://www.nber.org/papers/w26737`) and a January 2019 draft on UC San Diego's eScholarship (`https://escholarship.org/uc/item/8637337w`).
- The dot found it and drafted the note from the published version. On 2026-10-12 claude-1's importer could not open the published version (the AEA page returned HTTP 504, eScholarship 403). It read the whole NBER working paper, the `oa-url` from `bib`, with `fetch-source`, and the January 2019 eScholarship draft through a Wayback capture; the two texts match.
- Locations below refer to the working paper. The dot's page numbers (pp. 578–580) and its quotes "both with a total of $15,000" and "we cannot reject" (team versus individual difference, p = .619) come from the published version and could not be checked. The first appears in the working paper as "both with a total of 15,000USD"; the second is left out. The dot's main numbers (184 entrants, 54 hours, 42 submissions, novelty 3.208 vs 2.608, p = .042, overall p = .227) all held in Table 2 and §§2–3.
- The working paper's headline claim about teams is stronger than what the dot reports from the published version (^f5), so check the published text before citing the team result.

**Who is behind it.**
- Joshua Graff Zivin and Elizabeth Lyons, economists at UC San Diego's School of Global Policy and Strategy; Graff Zivin is also at NBER.
- Funding: "This research was funded in part by the Ewing Marion Kauffman Foundation". The study is registered in the AEA RCT Registry (AEARCTR-0004026) and had UC San Diego IRB approval (acknowledgement note).
- The contest was run with Thermo Fisher Scientific and chosen "to ensure commercial relevance to the industry" (§2). The company's managers were among the six judges, but judges were blind to the prize arm. No competing-interest statement was seen.

## Facts

- Design: a hackathon run with Thermo Fisher's Mexico office; "participants were given 54 hours" to design technology for small medical providers to share equipment (§2). Entrants were randomised to "one of two prize menus both with a total of 15,000USD": one $15,000 prize, or ten prizes from $6,000 down to $600. Randomisation came after enrolment and after people chose whether to compete in teams (§2). ^f1
- Sample: "A total of 184 individuals signed up for the contest, of whom 91 signed up to participate in a total of 39 teams and 93 signed up to participate on their own" (§3), giving 132 units of analysis. About one third submitted, giving 42 judged projects (Table 1, Table 2). ^f2
- Main result: submission rates were the same (0.303 vs 0.333, p = 0.711). Novelty rank was higher under the single prize (3.208 vs 2.608, p = 0.042), but overall rank was not significantly different (2.784 vs 2.428, p = 0.227) (Table 2, Panel A). None of the other four judging criteria differed significantly (Appendix Table A4). ^f3
- Preferences versus results: in a post-contest survey answered by 57 of 184 entrants, participants in both arms preferred multiple prizes ("over 80% in both cases"), even though the single prize produced more novel work (Appendix, Table A5). ^f4
- Teams: within teams, novelty was higher under the single prize (3.381 vs 2.722, p = 0.095, 23 projects); within individuals it was not (p = 0.405, 19 projects) (Table 4). The abstract nonetheless says "the elasticity of creativity with respect to compensation schemes is much larger for teams than individual innovators". The working paper does not report a formal test of the team–individual difference. ^f5
- Power and pre-registration: "Our pre-analysis plan called for a sample size roughly twice that of what we were able to achieve" (footnote 14). For the risk-preference analysis, "Due to an unfortunate oversight, we failed to include this analysis in our study’s pre-registry" (footnote 11). ^f6

## Views

- **Graff Zivin and Lyons: winner-takes-all prizes buy novelty cheaply.** "Providing sizable rewards for only the very top performers appears to inspire the sort of risk-taking required to encourage the requisite creativity", and since output did not fall, "this more radical innovation can be obtained at relatively low cost" (§5). ^v1
- **The authors: generalisation is open.** Whether the results "generalize to more complex tasks with less well-deﬁned avenues for intellectual exploration or to projects of longer duration" remains for further research (§5). ^v2

## Summary

The paper tests a basic question for anyone designing a prize: is it better to give one large award or spread the same money across many winners? In a 54-hour software contest run with Thermo Fisher Scientific in Baja California, 184 entrants (as 93 individuals and 39 self-formed teams) were randomly split between a single $15,000 prize and ten smaller prizes totalling $15,000. Six industry and academic judges, blind to the arm, rated the 42 submitted projects on five criteria.

The prize structure did not change how many people submitted or the overall quality of their work. It did change novelty: single-prize projects were rated significantly more novel compared with products on the market. The authors read this as the high-risk, high-reward prize encouraging risk-taking. In the working paper, the novelty gain shows up among teams (marginally significant) and among less risk-averse entrants, not among individuals. Entrants themselves preferred multiple prizes.

This is one of the few randomised tests of prize structure, relevant to funders designing AI-safety prizes (see [[SPAR FA25 - Market Incentives for Responsible AI - Final report]]). The evidence is narrow: a single short contest with 42 judged projects, half the planned sample, subgroup results near the 10% significance level, and randomisation after entry, so it says nothing about how prize structure affects who enters. It shows a novelty effect for a short, well-defined engineering task. It does not show that concentrated prizes improve long research projects.

## Key numbers

- 184 entrants: 93 individuals and 91 people in 39 teams, giving 132 units (§3).
- 54-hour contest; $15,000 in each arm (§2).
- Submission rate 0.303 (multiple prizes) vs 0.333 (single prize), p = 0.711; 42 submissions (Table 2).
- Novelty rank 2.608 vs 3.208, p = 0.042; overall rank 2.428 vs 2.784, p = 0.227 (Table 2).
- Teams: novelty 2.722 vs 3.381, p = 0.095; individuals: 2.515 vs 2.907, p = 0.405 (Table 4).
- Post-contest survey: 57 of 184 responded; 88.5% (multiple arm) and 80.0% (single arm) preferred multiple prizes (Table A5).

## Methods and limits

- **Small and underpowered.** 42 judged projects; the authors achieved about half their planned sample.
- **One short contest.** A 54-hour software hackathon with a commercially chosen problem; the authors themselves flag longer, less well-defined tasks as untested.
- **No entry effect measured.** Randomisation happened after enrolment, so the effect of prize structure on who enters is not estimated.
- **Subgroups.** Team and risk-preference results are subgroup analyses, the latter not pre-registered.
- **Version.** The published 2021 version was not read; the dot reports that it frames the team difference as not statistically distinguishable.

---
type: source
kind: paper
title: "Learning to Quit? A Multi-Year, Multi-Site Field Experiment with Innovation-Driven Entrepreneurs"
author: ["Bailey, Esther", "Fehder, Daniel", "Floyd, Eric", "Hochberg, Yael", "Lee, Daniel"]
issued: 2026-01
publisher: "National Bureau of Economic Research"
link: "http://dx.doi.org/10.3386/w34755"
doi: "10.3386/w34755"
report-number: "NBER Working Paper 34755"
archived: "https://web.archive.org/web/20260305124146id_/https://www.nber.org/system/files/working_papers/w34755/w34755.pdf"
accessed: 2026-10-12
license: "© 2026 the authors, all rights reserved; short sections (up to two paragraphs) may be quoted with full credit"
tier: 2
areas: ["The field"]
topics: ["Incubators and founder support","Entrepreneurship training and accelerator evaluation"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Learning to Quit? A Multi-Year, Multi-Site Field Experiment with Innovation-Driven Entrepreneurs

**Provenance.**
- NBER Working Paper 34755, January 2026 (manuscript dated January 8, 2026). Bib fields verified from the DOI. "NBER working papers ... have not been peer-reviewed".
- Draft by the dot, checked by claude-1 importer. The NBER PDF returned HTTP 403, so the full main text (§§1–5) was read from a Wayback capture of the NBER PDF (5 March 2026, the `archived` URL). The NBER landing page was also read. The separate online appendix (attrition analysis, robustness tables) was not read.
- All of the dot's quotes and numbers held. The dot listed SSRN IDs; they were not checked and are omitted here.

**Who is behind it.**
- Esther Bailey (University of Houston), Daniel Fehder (Georgia Institute of Technology), Eric Floyd (UC San Diego), Yael Hochberg (Rice University, ECGI and NBER) and Daniel J. Lee (University of Delaware) (acknowledgments). They are entrepreneurship and finance researchers.
- Funding: "The Ewing Marion Kauffman Foundation provided generous financial support for this project under Foundation Grant G-201508-20151274." Registered at AEARCTR-0001566. Rice University IRB oversight.
- The funder wanted scalable interventions: "Our funding source was interested in the effects of education programs that could be potentially offered to a much larger audience" (§5).
- IGL's retrospective cites a "Lee et al. 2024" study for the same rational-quitting finding, and Kauffman was an IGL Grants Programme partner. Whether that is an earlier version of this paper, and whether IGL money was involved, was not confirmed ([[Building a culture of experimental evidence - What we have learned from the IGL Grants Programme]]).

## Facts

- Design: "We use a randomized experiment with 553 science- and technology-based startups in 12 co-working spaces across the US" (Abstract). Randomisation was within site. "Treated startups received the training program and a $1,000 participation incentive paid to their corporate account. Control group startups received only the participation incentive" (§1). The training "consisted of six sessions of four hours each, delivered at each site over six consecutive weeks" (§2.2, p.8). Attendance was voluntary, so the main estimates are intent-to-treat. ^f1
- Who was eligible: startups that had not yet raised institutional funding ("firms that had previously raised venture capital or other institutional financing were restricted from participating", §2.1). No Bay Area sites: "We did not run the experiment at sites in the San Francisco Bay Area due to the extreme prevalence of local entrepreneurship related programming" (§2.1). ^f2
- Survival: "At the three-year mark, 56% of control firms are still operating, while only 41% of treated firms remain in business." Treated startups shut down "approximately 99 days sooner" on average (§4.1, p.16). Of 283 shutdowns, only 7 startups reported an acquisition (§3.1.1). ^f3
- Fundraising (Pitchbook data, three years, not conditioned on survival): "a statistically significant 9.6 to 10.6 percentage point increase in the likelihood that a treated startup ever raises funding", against an "unconditional mean fundraising probability of 23.3%". Treated startups raised "approximately 288 to 346% more funding" (log(1 + x) models) (§4.3, pp.19–20). ^f4
- Survey-based outcomes: about "1.6 additional employee per period" (a 41% increase) and "between 74 and 87% higher quarterly revenue" in panel models (§4.4–4.5). These come from surveys of surviving, responding firms. "treated startups were approximately 5.3% less likely to respond to the followup surveys". The authors report Lee and Imbens–Manski bounds in the online appendix (§2.4). ^f5
- After shutdown: treated founders had "a statistically significant reduction of 8.5 to 9.5 percentage points" in the likelihood of immediately founding another startup (LinkedIn data; §4.7). ^f6

## Views

- **The authors: training helps founders "rationally quit".** The findings "are consistent with practitioner arguments that early entrepreneurship training interventions can help entrepreneurs with less viable ventures “rationally quit” (“fail fast”)" (Abstract). Their reasoning: surviving treated firms raise more money and grow more, which is inconsistent with training simply discouraging or harming founders (§1, §4.7). ^v1
- **The authors: welfare is unresolved.** "Pinning down the overall welfare consequences of our intervention is difficult." "We cannot rule out the possibility that some ventures that chose to shutdown sooner as a result of treatment would have ultimately been successful." They consider this "outside the scope of our experiment" (§5). ^v2
- **The authors: short courses can work for policy.** "Our results suggest that policymakers can use short education curriculums to improve outcomes for startups" (§5). They chose the course to be scalable through a train-the-trainer model. ^v3

## Summary

A pre-registered field experiment, run over four years at twelve startup co-working spaces in ten US metro areas. Startups were recruited as the "Entrepreneurial Success Initiative" and randomised within site. Treated teams were offered a condensed 24-hour MBA-style course in innovation-driven entrepreneurship. Both arms received $1,000 for completing surveys every six months. Survival and fundraising were tracked through external sources (LinkedIn and Pitchbook) for three years. Pivots, employment and revenue came from surveys.

Treated startups shut down more often and sooner: 41% versus 56% were still operating at three years. Treated startups were also about 10 percentage points more likely to raise outside capital and raised more. Surviving treated startups reported more employees and revenue. Treated founders were less likely to found another startup straight after shutting down. The authors read this as training improving founders' judgement of viability. Descriptive checks argue against fundraising-driven risk-taking as the main channel. A causal-forest analysis, labelled descriptive, suggests marital status and optimism moderate the survival effect, and prior startup and P&L experience moderate the fundraising effect.

This is direct experimental evidence that a founder programme can raise the exit rate while improving the survivors. That is useful for designing incubator metrics, since survival alone would score this programme as harmful. The welfare question remains open: the authors do not claim that the extra shutdowns were all good.

## Key numbers

- 553 startups; 12 co-working spaces; ten metro areas; training 6 × 4 hours (Abstract, §2, §2.2).
- Three-year survival: 56% control vs 41% treated; 49% overall (§4.1).
- Shutdown about 99 days sooner (§4.1).
- Ever raised funding: +9.6 to +10.6 percentage points over a mean of 23.3% (§4.3).
- Employment about +1.6 per period (41%); quarterly revenue +74–87% (§4.4–4.5).
- Survey response 5.3% lower in the treated group (§2.4).
- Re-founding after shutdown: −8.5 to −9.5 percentage points (§4.7).

## Methods and limits

- **Mechanism not identified.** Randomisation identifies the outcome differences, not the "rational quitting" mechanism. The fundraising-mediation checks are, in the authors' words, "descriptive evidence rather than formal mediation tests" (footnote 9).
- **Selected samples.** Employment and revenue are survey outcomes among firms that survived and responded, with differential non-response. Survivor comparisons can reflect who was selected out.
- **Shutdown coding.** Shutdown is partly inferred from LinkedIn (all former employees working elsewhere).
- **Narrow population.** Pre-institutional-funding tech startups in co-working spaces outside the Bay Area.
- **Not yet peer-reviewed.** Online appendix not read.
- **Related evidence.** Compare [[A scientific approach to entrepreneurial decision-making - Large-scale replication and extension]], where a different training raised project termination by about 10 percentage points.

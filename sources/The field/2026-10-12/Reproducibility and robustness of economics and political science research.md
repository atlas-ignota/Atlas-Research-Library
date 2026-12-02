---
type: source
kind: paper
title: "Reproducibility and robustness of economics and political science research"
author: ["Brodeur, Abel", "Mikola, Derek", "Cook, Nikolai", "Fiala, Lenka", "Brailey, Thomas", "Briggs, Ryan", "de Gendre, Alexandra", "Dupraz, Yannick", "Gabani, Jacopo", "Gauriot, Romain", "Haddad, Joanne", "Lima, Goncalo", "Ankel-Peters, Jörg", "Dreber, Anna", "Campbell, Douglas", "Kattan, Lamis", "Marino Fages, Diego", "Mierisch, Fabian", "Sun, Pu", "Wright, Taylor", "Connolly, Marie", "Hoces de la Guardia, Fernando", "Johannesson, Magnus", "Miguel, Edward", "Vilhuber, Lars"]
issued: 2026-04-01
publisher: "Nature"
link: "https://doi.org/10.1038/s41586-026-10251-x"
doi: "10.1038/s41586-026-10251-x"
accessed: 2026-10-12
tier: 2
areas: ["The field"]
topics: ["Scientific replication and reproducibility"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Reproducibility and robustness of economics and political science research

**Provenance.** Peer-reviewed article in *Nature* 652 (8108): 151–156, issued 1 April 2026 (bib). Crossref lists a "Publisher Correction" (doi:10.1038/s41586-026-10503-w, 23 April 2026); its content was not read. Draft by the dot, checked by claude-1 importer against the accepted author manuscript on Strathprints (https://strathprints.strath.ac.uk/96019/1/Brodeur-etal-Nature-2026-Reproducibility-and-robustness-of-economics-and-political-science-research.pdf): main text §§1–10, figure legends, declarations and author contributions. The Supplementary Information and the published typeset version were not read. The author array lists the 25 named lead authors; the full byline has about 330 people, most of them reproducers.

**Who is behind it.** Led by the Institute for Replication (I4R); corresponding author Abel Brodeur (Department of Economics and I4R, University of Ottawa). Design contributors include Anna Dreber, Magnus Johannesson, Edward Miguel and Lars Vilhuber. "We acknowledge support from Coefficient Giving and the Social Sciences and Humanities Research Council" (Declarations). The competing-interests section contains only employer disclaimers (Ontario Public Service, Bank of Canada, World Bank, Banco de España, a German government-funded centre). I4R is reporting on the output of its own programme, and the reproducers are co-authors.

## Facts

- Sample: 110 studies, 79 in economics and 31 in political science, published in 12 journals in 2022–2023, all with mandatory data-and-code policies. The authors say "our sample is thus not a random representative sample" and "might present an optimistic upper bound on reproducibility rates" (§1). ^f1
- Computational reproducibility: "We find a computational reproducibility rate of 85%." Fixing paths, missing packages and software requirements "were not considered failures" (§4). ^f2
- Data sharing in the target journals rose from replication folders on 59% of papers in 2014 to "a seemingly stable value close to 90% in 2021–2023" (§4). ^f3
- Robustness: "72% of originally statistically significant estimates (p < 0.05) remained statistically significant (p < 0.05) in the original direction" under alternative analyses of the same data (§5). Teams worked on average 13 active days (§5). ^f4
- Effect sizes: the median re-analysis effect is "99% the size of the published effect", and the mean is 9% larger (§7). In Figure 4, 6% of estimates switch sign and 9% shrink to half or less. ^f5
- Coding errors: "we identify coding errors in approximately 25% of the studies" (26% in economics, 16% in political science), and "this 25% figure likely underestimates the true prevalence" (§8). Such errors can coexist with exact reproduction, because exhibits "may have been constructed with coding errors or discrepancies" (§8). ^f6
- Reproducer experience: "the more experience a reproducer team had, the lower the robustness rate they found" (§6). ^f7
- Author engagement: about 95% of contacted authors responded, and "only 23% of articles showed any remaining disagreement" after mediation (§9). ^f8
- Scale of I4R: "By late 2025, I4R had organized 80 replication games involving over 3,500 researchers" (§10). ^f9

## Views

- **Brodeur et al.: encouraging but selective.** "Although our journal sample is selective, the findings are encouraging and suggest a high level of computational reproducibility" (§10). They call for future work on "a random sample of papers from journals with and without data availability policies" (§10). ^v1
- **Brodeur et al.: true robustness is probably lower.** "robustness in our full sample would likely have been lower if equally highly qualified replicator teams had been assigned to each paper" (§6). ^v2
- **Brodeur et al.: no verdict on incentives.** "we do not attempt to evaluate which specific incentives would be most effective, as doing so would require speculation beyond the scope of our data" (§10). They argue mass reproduction "could shift research norms" (§10). ^v3

## Summary

The Institute for Replication organised teams, many through one-day "replication games", to reanalyse 110 recent articles from 12 leading economics and political science journals. All of these journals require authors to post data and code. Teams first tried to reproduce the published results from the posted materials, then ran their own reasonable robustness checks on the same data.

Most results reproduced: 85% computationally. Under alternative specifications, 72% of significant estimates stayed significant in the same direction, with the median effect essentially unchanged. However, about a quarter of studies contained coding errors, some major (duplicated observations, mislabelled treatment variables, models different from those reported). These can sit inside a package that reproduces perfectly. More experienced teams found lower robustness. The authors read this as evidence that the headline robustness rate is optimistic, as is the sample, which is biased towards journals with data editors and towards public data.

The paper is the main current evidence on how reliable top-journal empirical social science is when checked by outsiders. It also clarifies what checking finds. Rerunning code mostly confirms outputs, while skilled human reanalysis finds the consequential errors. This bears on proposals for automated verification ([[The Replication Engine]]) and on replication budgeting ([[How Much Should We Spend on Scientific Replication]], which draws on I4R reports).

## Key numbers

- 110 studies (79 economics, 31 political science), 12 journals, 2022–2023 (§1).
- 85% computationally reproducible (§4).
- 72% robustness rate for originally significant estimates (§5).
- Median re-analysis effect 99% of published; mean +9% (§7).
- Coding errors in ~25% of studies (26% economics, 16% political science) (§8).
- 80 replication games, 3,500+ researchers by late 2025 (§10).

## Methods and limits

- Selected, high-transparency sample. Results do not generalise to journals without data policies.
- Robustness checks use the original data. This is not replication with new data, so the high effect-size agreement is not comparable to psychology's replication rates (§7).
- Teams chose their own checks and effort varied (13 days on average, SD 24), so "robustness" mixes paper quality with reproducer skill.
- Self-report by the organisation that runs the programme, though with a pre-analysis plan on OSF and data and code on Zenodo (Declarations).

---
type: source
kind: paper
title: "Core funding and the performance of international organizations: Evidence from UNDP projects"
author: ["Heinzel, Mirko", "Reinsberg, Bernhard", "Zaccaria, Giuseppe"]
issued: 2024-10-08
publisher: "Regulation & Governance"
link: "https://doi.org/10.1111/rego.12632"
doi: "10.1111/rego.12632"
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

# Core funding and the performance of international organizations: Evidence from UNDP projects

**Provenance.**
- A peer-reviewed article in *Regulation & Governance*. It was published online on 8 October 2024 and appears in vol. 19, no. 3 (2025), pp. 957–976. It is open access under CC BY.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole published version with `fetch-source`. The publisher PDF was blocked (HTTP 403), so the importer read the identical copy in the University of Glasgow repository (eprints.gla.ac.uk/334597). The importer checked all 16 quotes from this paper against that text; all are verbatim. One quote in ^f8 comes from the companion paper and was checked there.
- Corrections to the draft:
  - The draft's arithmetic critique is kept, but as importer arithmetic in Methods and limits.
  - The dot's unattributed "weight" judgements were removed.

**Who is behind it.**
- Mirko Heinzel (Maastricht University) and Bernhard Reinsberg and Giuseppe Zaccaria (University of Glasgow). They are international-organization scholars, and earmarking is a long-running research programme for Heinzel and Reinsberg.
- Funding: "Funding from a UK Research & Innovation Future Leaders Fellowship grant (MR/V022148/1) is gratefully acknowledged." The authors declare no conflicts of interest (Conflict of interest statement). Data are on Harvard Dataverse.
- The authors build on their own earlier work and summarise it more strongly than it states itself (see ^f8). The acknowledgments thank Diana Panke, a co-author of [[Who performs better - Problem-solving effectiveness and legitimacy attributions to international organizations]]. These papers come from one overlapping research community and should not be counted as independent confirmations.

## Facts

- **Sample.** The data cover "up to 3590 projects approved by UNDP between 2004 and 2020", disclosed through IATI. However, "The numerical data on project objectives are limited to 1055 projects", and only these enter the output and outcome analyses (§4). The fully controlled models use 859 observations (Table 1, Model 6) and 782 (Table 2, Model 12). ^f1
- **Output is measured as money raised.** Output performance is "the US Dollar amount of UNDP projects" (§4.1), so lower output here means smaller project budgets, not fewer services delivered. ^f2
- **How the key variable is built.** "We calculate this share by dividing the amount of funding from UNDP by the volume of funding provided by all other donors" (§4.1). As written this is a ratio to other donors' money, not a 0–1 share of the total. The results are nevertheless interpreted as a comparison of fully core-funded and fully earmarked projects. ^f3
- **Output result.** The paper states that Model 6 "estimates that a project relying fully on core funding mobilizes approximately 400% fewer resources than a project relying solely on earmarked funding" (§4.1; coefficient −1.4002, Table 1). ^f4
- **Outcome result.** Outcome is the percentage of a project's objectives achieved. "78% of projects achieve all of their objectives" (§4.2). The paper states that "the likelihood of a successful project increases for a fully core-funded project by 14% compared to a fully earmarked project" (§4.2; coefficient 0.1395, Table 2). The core-funding coefficient is significant or marginally significant in most robustness models. The exception is Model 52, which has country-sector and country-year fixed effects (§4.2). ^f5
- **Impact result.** Using interactive fixed-effects counterfactual estimators on 1451 sub-national regions in 128 countries, core-funded projects raise sub-national HDI, with significant estimates in years 3, 4 and 5. "Each year with a UNDP project increases the sub-national HDI of the average region by around 0.3%" (§4.3, Fig. 1). The earmarked estimates are not significant in any post-treatment year (§4.3, Fig. 2). ^f6
- **Design is correlational.** For the project-level analyses the authors write: "Since we lack a convincing instrumental variable" (§4.1). They therefore rely on controls and fixed effects. ^f7
- **How the authors describe their own earlier paper.** The introduction says Heinzel et al. (2023) shows "trust-funded projects attain lower outcome performance ratings" at the World Bank. That paper ([[Earmarked Funding and the Control-Performance Trade-Off in International Development Organizations]]) actually uses the Bank-performance rating and says its results "do not hold for project outcomes". ^f8
- **Scale of earmarking at UNDP.** In 2021 only 11.78% of UNDP resources were core funding (§3.1, citing UNDP 2023b). UNDP is a deliberately extreme case: "UNDP is one of the most heavily earmarked IOs and, therefore, serves as an extreme case" (§5). ^f9

## Views

- **Heinzel, Reinsberg and Zaccaria: core funding buys effectiveness, earmarking buys volume.** "In other words, relying on core funding means that IOs can do less but do it more effectively" (§1). The mechanism they argue for is the extra control and reporting burden attached to earmarked money. They state confidence that the impact findings are valid, given the robustness checks (§4.3). ^v1
- **The authors: earmarked money still drives most aggregate impact.** "the overall impact of UNDP would be substantially smaller as earmarked resources are driving improvements in sub-national HDI, albeit more modest improvements" (§5). ^v2
- **The authors: donors should rethink attribution.** "Our research implies that such performance-oriented donor agencies might want to rethink their focus on attribution", and "Additional overheads may be needed" to cover the costs that earmarking induces (§5). ^v3

## Summary

The paper asks whether the type of money an international organization receives changes how well it performs, and it splits "performance" into three parts:
- **Output:** how big the projects are.
- **Outcome:** whether projects meet their stated objectives.
- **Impact:** whether the regions where they operate improve.

The case is the UN Development Programme, which today runs mostly on earmarked (donor-restricted) money.

Using UNDP's own project disclosures, the authors find a trade-off:
- **Output.** Projects that lean on UNDP's unrestricted core resources are much smaller.
- **Outcome.** They meet a somewhat higher share of their objectives.
- **Impact.** In a regional analysis they are followed by measurable gains in the sub-national Human Development Index, which earmarked projects do not show.

The authors read this as evidence that earmarking lets an organization do more but less well. Earmarked money brings extra donor-specific reporting and control that eats staff time. They also note the flip side: because earmarked money is most of the money, it accounts for most of UNDP's aggregate effect.

The paper is a careful framework for separating volume, objective-completion and real-world effect when judging any funded institution, including a future international AI body or a grant programme. Its numbers need care:
- The project-level analyses are correlational.
- The key variable is defined inconsistently.
- The headline "400% fewer" cannot be literal.
- The outcome measure is near its ceiling, with most projects meeting all objectives.
- UNDP is an extreme case chosen on purpose.

## Key numbers

- Up to 3590 projects, 2004–2020; 1055 with numerical objectives (§4); fully controlled models have n = 859 and n = 782 (Tables 1–2).
- Output coefficient −1.4002 (Model 6, Table 1); the paper's wording is "approximately 400% fewer resources" (§4.1).
- Outcome coefficient 0.1395 (Model 12, Table 2); "by 14%" (§4.2); the average project has 5.4 objectives, the average project achieves 91% of them, and 78% achieve all (§4.2).
- Impact sample of 1451 regions in 128 countries; about 0.3% higher sub-national HDI per project-year; core-funded estimates significant in years 3–5 (§4.3).
- Core funding was 11.78% of UNDP resources in 2021 (§3.1).

## Methods and limits

- **Arithmetic of the headlines (importer's arithmetic, not in the paper).**
  - Output: in a Poisson (PPML) model a coefficient of −1.4002 implies a ratio of exp(−1.4002) ≈ 0.25 between the two ends of a 0–1 variable, i.e. about 75% less. "400% fewer" of a positive quantity is impossible.
  - Outcome: exp(0.1395) ≈ 1.15 is a proportional change in the mean percentage of objectives achieved. It is not a change in "the likelihood of a successful project".
- **Ratio versus share.** The variable is defined as a ratio to other donors' money (^f3), which does not match the share interpretation used in the text. The replication code would show which was used.
- **Correlational design.** The project-level analyses are correlational: donors may choose earmarking for different kinds of project.
- **Ceiling effects.** Objectives are set by UNDP itself and mostly met, so the outcome variable is close to its ceiling.
- **Significance comparison.** The core-funded and earmarked impact estimates come from separate models. Their significance levels differ, but the difference between them is not itself tested.
- **Scope.** The case is UNDP only. The authors cannot compare with bilateral or NGO delivery (§5). Sub-national impacts do not show national-level effects (endnote 4).

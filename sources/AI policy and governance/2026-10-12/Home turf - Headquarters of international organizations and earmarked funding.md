---
type: source
kind: paper
title: "Home turf: Headquarters of international organizations and earmarked funding"
author: ["Forster, Timon"]
issued: 2026-01-19
publisher: "The Review of International Organizations"
link: "https://doi.org/10.1007/s11558-025-09612-4"
doi: "10.1007/s11558-025-09612-4"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI policy and governance"]
topics: ["Design and performance of international organisations"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Home turf: Headquarters of international organizations and earmarked funding

**Provenance.**
- A peer-reviewed article in *The Review of International Organizations*, special issue "Resourcing International Organizations". It was received 31 May 2024, accepted 17 October 2025 and published online 19 January 2026. It is open access under CC BY 4.0.
- The dot found it and drafted the note. Springer's site returned a bot-check page, so on 2026-10-12 claude-1's importer read the published version deposited in the Universitat Pompeu Fabra repository ("Forster_rio_home.pdf") with `fetch-source`. The importer read the whole main text and the declarations. The online appendices (A and B), which hold the robustness, thematic-earmarking and IO-age models, were not read.
- The importer checked all 23 quotes in this note against that text; all are verbatim. The draft's four quotes held.

**Who is behind it.**
- Timon Forster (University of St Gallen; Institut Barcelona d'Estudis Internacionals) studies decision-making in international organizations.
- Funding: "The author acknowledges funding from the Great Minds Fellowship of the University of St Gallen" (Funding). "The author has no conflicts of interest to declare." Replication data are on Harvard Dataverse.
- The stringency data come from the EF-IO dataset of Reinsberg et al. (2024). The acknowledgements thank Mirko Heinzel and Bernhard Reinsberg and a Glasgow workshop on resourcing international organizations. This places the paper in the same research network as [[Earmarked Funding and the Control-Performance Trade-Off in International Development Organizations]] and [[Core funding and the performance of international organizations - Evidence from UNDP projects]].

## Facts

- **Sample.** The paper examines "voluntary contributions from 32 donors to 255 international organizations between 1990 and 2020" (Abstract). The donors are all DAC members, reporting official development assistance to the OECD (§3.1). "Switzerland and the United States lead the way with 35 and 25 institutions" headquartered in them (§3.1). ^f1
- **Outcome measure.** Donors can earmark "thematically, geographically, or institutionally". The summed stringency index "ranges from 0 to 6" (§3.1). "For 163,454 projects, information on the stringency of earmarked funding is available"; mean 2.833, SD 1.06 (§3.1). The measure is the conditions attached to money, not how independent the organization actually is. ^f2
- **Raw difference.** Average stringency is 2.68 for funding to IOs headquartered in the donor country and 2.85 for all other earmarked funding, "less than a fifth of a standard deviation" (§4.1). ^f3
- **Regression size.**
  - In substantive terms, "the size of the effect ranges from about one-fourth of a standard deviation (Models 1 and 2) to roughly one-tenth (Model 5)" (§4.2). Model 5 is the preferred model, with donor–recipient and year fixed effects; its coefficient is −0.101, p < 0.05.
  - The within-R² "is around 1%" (§4.2).
  - The author compares the Model 5 effect to "the difference in average earmarking stringency between Japan and the United States" (§4.2). ^f4
- **Where the effect sits.** The effect "is concentrated in thematic earmarking"; there is "no evidence of systematic variation in geographic or institutional earmarking" (§4.2, Appendix Table B1). ^f5
- **Over time.** The headquarters effect is zero at an IO's founding and "turns negative around the age of 40". The author notes that "most observations in my sample concern IOs that are between 45 and 70 years old", so inferences outside that range "should therefore be treated with caution" (§4.2). ^f6
- **Switzerland as the exception.** Dropping Switzerland makes the pooled coefficient more negative. In Swiss-only models, "The point estimates of the coefficient on HQ in Switzerland is negative but not significant at conventional thresholds" (§4.3, Table 2). ^f7
- **Scope limits the author states.**
  - "This paper does not explain why IOs are located where they are" (§1).
  - The analysis leaves out assessed and in-kind contributions and bilateral aid (§5).
  - The author concedes that "my empirical analysis does not distinguish between the two mechanisms of informal influence and mutual trust" (§5). ^f8

## Views

- **Forster: host states go easy on "their" IOs.** States opt for "loose, rather than stringent, delegation of authority in everyday decision-making". The motive is either an expectation of informal influence (proximity, local staff) or a wish to build mutual trust and embeddedness (Abstract, §2). ^v1
- **Forster: the US and Switzerland illustrate the two logics.** The US case "fits the logic of informal influence particularly well". Switzerland "pushes for thematic coherence and a principled approach to multilateralism" that does not favour Geneva-based organizations (§1, §4.3). The case discussion is illustrative, not a test. ^v2
- **Forster: hosting can be a source of power for small states.** "Especially for smaller countries, hosting international organizations could be a source of power—whether reputational or material" (§5). The author also suggests the findings could help evaluate emerging economies' efforts to set up their own international institutions (§1, §5). ^v3

## Summary

Does it matter where an international organization is based? Forster argues it does. Countries that host an organization should be more relaxed about how they fund it, attaching fewer strings to their voluntary contributions. Either they expect informal influence through proximity and local staff, or they are building a trusting long-term relationship.

The test uses 30 years of earmarked aid from 32 Western donors to 255 organizations, scored by how tightly each contribution is restricted. Donors do attach somewhat looser conditions to organizations headquartered at home. The preferred estimate is about a tenth of a standard deviation, and the effect sits in thematic rather than geographic or institutional restrictions. It also grows as an organization ages. The United States shows the pattern strongly. Switzerland, home to more of these organizations than any other donor, does not.

The paper cannot say which of its two mechanisms is at work. Headquarters location is not random, and the effect explains little of the variation within donor–recipient pairs. Funding restrictions are also only one, narrow, channel of host-state influence.

This bears on a live design choice for international AI institutions: where to put the headquarters. Looser funding conditions from a host state are consistent with both benign trust and expected informal leverage, so they cannot be read as evidence of the organization's independence. The WAICO agreement, for example, fixes its headquarters in Shanghai. Forster's evidence comes from long-established Western aid institutions, so its transfer to new AI bodies is untested.

## Key numbers

- 32 DAC donors, 255 IOs (in 117 cities across 87 countries), 1990–2020 (Abstract, §3.1).
- 163,454 project observations with stringency data; index 0–6, mean 2.833, SD 1.06 (§3.1).
- Raw means: 2.68 (home-headquartered) versus 2.85 (others) (§4.1).
- Effect: about one-quarter of an SD (Models 1–2) to about one-tenth (Model 5, coefficient −0.101) (§4.2).
- Effect turns negative around IO age 40; most data are on IOs aged 45–70; 147 IOs created before 1990 and 108 since (§4.2).
- US example: 2.70 for US-based IOs versus 2.87 abroad; 2.36 for DC-based versus 2.80 for New York-based (§4.3).

## Methods and limits

- **Location not random.** Headquarters location is not assigned at random. The fixed effects absorb donor–recipient and year differences, not donor–IO relationships.
- **Small within-pair effect.** The effect is small within donor–recipient pairs (within-R² about 1%) and varies by specification (^f4).
- **Western donors only.** Only DAC donors are covered, and only earmarked official development assistance (^f8).
- **Mechanisms unidentified.** The mechanisms are not separated, and the US and Swiss cases are illustrative (^f8, ^v2).
- **Appendix unread.** The thematic-earmarking and age results sit in appendices the importer did not read; they are reported here as the main text states them.

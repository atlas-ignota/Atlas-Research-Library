---
type: source
kind: paper
title: "How Sovereign Is Sovereign Compute? A Review of 775 Non-U.S. Data Centers"
author: ["Richardson, Aris", "Yi, Haley", "Nie, Michelle", "Wisdom, Simon", "Price, Casey", "Weijers, Ruben", "Veld, Steven", "Baker, Mauricio"]
issued: 2025-07-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.00932"
arxiv: "2508.00932"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance"]
topics: ["Middle powers and sovereign AI compute"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Sovereign Is Sovereign Compute? A Review of 775 Non-U.S. Data Centers

**Provenance.** An arXiv preprint. v1 was submitted on 30 July 2025 (the `issued` date above, from `bib`) and v2 on 3 May 2026. The dataset is at https://github.com/alarichardson/non-us-data-center-registry. The dot found it, probably through the reading list in [[Middle Powers and Transformative AI - Request for Proposals]], and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF (main text, limitations and the appendix tables and captions) and checked every quote. The dataset and its 1,000+ quotes were not opened, and the figures exist only as images.

**Who is behind it.**
- Aris Richardson and Mauricio Baker (RAND).
- Michelle Nie (Center for a New American Security).
- Steven Veld (Institute for AI Policy and Strategy).
- Ruben Weijers (Delft University of Technology).
- Haley Yi, Simon Wisdom and Casey Price (independent).
- The v2 PDF has no acknowledgements, funding or competing-interests section.
- The framing is partly US-strategic: the findings "can support strategy by helping the U.S. prioritize countries to engage when enforcing AI strategy internationally" (§1).
- The institutional affiliations do not mean the institutions endorse the paper.

## Facts

- Sample: "This dataset catalogs 775 data center projects across 123 countries (after searching 193 countries), with data collection ending in the third quarter of 2024" (§2.1, p.4). The projects include planned ones as well as existing ones, and one entry can cover several facilities. ^f1
- Search method: Perplexity queries country by country, followed by manual checks. "No information was recorded directly from AI-generated summaries; all data entered into our dataset was reviewed manually" (§2.1, p.4). This is the authors' own account, not an audit. ^f2
- Measure: "we use reported investment value in the data center projects as a proxy for compute capacity" (§2.3, p.5). The dataset records $360 billion of existing and planned investment (§3.1, p.6). ^f3
- US operators: "U.S. companies served as operators for 18% of data center projects in our dataset, accounting for 48% of total data center value" (§3.3.1, p.6). Among projects reported as AI projects, the figures are 27% of projects and 56% of value. ^f4
- Chinese operators ran "8% of data center projects in our dataset, accounting for 5% of total investment value" (§3.3.2, p.6). For AI projects it was 6% of projects and 0% of AI value. The authors say this likely underestimates Chinese activity because of data gaps. ^f5
- Missing operators: "53% of all projects and 36% of total value—had no identified operator at all" (§3.3.3, p.7). Domestic operators account for 10% of projects and 11% of value. ^f6
- Any role, not only operator: US companies took part in "27% of data center projects in our dataset, 68% of total investment value, 41% of AI-designated projects, and 93% of AI project value" (§3.4.1, p.7). Among third-country projects, "there were U.S.-designed GPUs in every AI project with available information on the GPUs in the project" (§3.4.3, p.8). ^f7
- Headline extrapolation: "approximate jurisdictional reach of 76% globally (0.54 + (0.46 × 0.48)), or up to 80% for AI data centers" (§4, p.9). The 0.54 is Synergy Research Group's 2025 estimate of the US share of hyperscale capacity, which the paper repeats and this importer did not read. The authors note "This could be an overestimate, given the lack of public data on Chinese investments in data centers" (§4, p.8). ^f8
- Within the known-operator subset, "U.S. firms account for approximately 75% of the value" (§5.3, p.10). ^f9
- Setbacks (delays, cancellations, trouble finding customers) hit 12% of projects. Russia had the highest rate at 36% (§3.5, p.8; Table 2). ^f10
- The paper's legal premise is that claiming jurisdiction is not control: "When a government claims jurisdiction over a data center, that government does not necessarily gain control over that infrastructure or data" (§1, p.2). ^f11

## Views

- **Richardson et al.: operators are a second US lever.** Through the nationality principle, US operators "may represent the second most far-reaching regulatory lever available to the U.S. for influencing international AI development—second to export controls on key semiconductor technologies" (§5.1, p.9). They suggest "U.S. policymakers could explore ways to encourage firms to retain operational roles in strategic locations" (§5.1). This is a judgment; the paper does not rank the levers by any measure. ^v1
- **The authors: building locally is not sovereignty.** "building data centers locally does not guarantee digital sovereignty if those facilities are run by foreign entities" (Abstract). Countries should weigh control against performance: "the benefits of having a functional, high-capacity, or AI-optimized data center may outweigh the chance of exposure to foreign jurisdictional hooks" (§5.2, p.9). Constrained countries "may choose to redirect their investments toward more targeted goals, such as AI applications or workforce development" (§1, p.3). ^v2
- **The authors: the numbers are rough.** They call the 48% figure "an approximation based on public data" to be "interpreted as an initial estimate" (Abstract), and present all estimates as "rough approximations intended to capture directional trends" (§5.3). ^v3

## Summary

The paper tests whether "sovereign compute" built outside the US is actually under domestic control. It builds a public dataset of 775 non-US data-centre projects (existing and planned, collected up to Q3 2024) and codes who operates each one. Weighting by announced investment, used as a stand-in for compute, US firms operate about half the value and more than half of the AI-labelled value. With operators of any role counted, US firms appear in 93% of AI project value.

Because US law can reach US companies abroad (for example under the CLOUD Act), the authors argue that operators give Washington a "jurisdictional hook" that complements export controls. This builds on the compute-provider governance idea in [[Governing Through the Cloud]]. For other countries the lesson is that siting a data centre at home does not give legal control if a foreign firm runs it. The paper also catalogues setbacks, which are common where politics or resources are weak.

The headline "76% of global compute" adds Synergy's US-located share of hyperscale capacity to this sample's investment-weighted share. The two denominators are different, so the 76% is an illustration, not a measurement.

## Key numbers

- 775 projects; 123 countries; 193 countries searched; data to Q3 2024 (§2.1).
- $360 billion of recorded investment (§3.1).
- US operators: 18% of projects and 48% of value; AI projects 27% and 56% (§3.3.1; Table 1).
- Chinese operators: 8% and 5%; AI projects 6% and 0% (§3.3.2; Table 1).
- No identified operator: 53% of projects and 36% of value (§3.3.3).
- US companies in any role: 68% of value and 93% of AI value (§3.4.1).
- 76% global and 80% AI "jurisdictional reach" (§4).
- About 75% US share among known-operator value (§5.3).
- 12% of projects with setbacks; Russia 36% (§3.5).

## Methods and limits

- The sample is built from news, government releases and industry reports. It is not a census, and planned projects are mixed with operating ones.
- Investment value is a weak stand-in for FLOP, and the authors concede it ignores non-linear costs and cost differences between countries.
- The "AI" label comes from public descriptions, not a hardware threshold.
- Missing data is large and probably not random. Chinese projects are likely under-reported, which pushes the US share up, while unknown operators could hide more US operators, which pushes it down. Neither effect gives a clean bound.
- A jurisdictional claim is not control. The paper presents no case of a government actually compelling a foreign-sited operator.
- The data stops in Q3 2024 even though v2 is dated May 2026. The authors themselves flag that later geopolitical shifts are not covered.

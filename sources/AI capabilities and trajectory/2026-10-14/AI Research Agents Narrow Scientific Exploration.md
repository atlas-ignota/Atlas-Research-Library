---
type: source
kind: paper
title: "AI Research Agents Narrow Scientific Exploration"
author: ["Tang, Yixuan","Yang, Yi"]
issued: 2026-05-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.27905"
arxiv: "2605.27905"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic monoculture and collective diversity"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Research Agents Narrow Scientific Exploration

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 4 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read v2 main text and supplementary construction, execution and metric-validation sections; not every prompt/example. Academic observational benchmark, not prospective deployment evidence. Version 2 expands the initial study substantially.

## Who is behind it

Hong Kong University of Science and Technology ISOM researchers; semantic-benchmark analysis of agent-generated proposals.

## Facts

- The analysis covers "219,655 valid AI-generated research ideas", 155 areas and 12 fields; its five framework conditions include zero-shot generation (v2, Section 2). Original benchmark construction, revised 2026-07-11. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Average embedding-distance breadth is 0.554 versus 0.599 for matched human-paper collections: “7.5% lower”. Section 4.1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Impact is inferred from “20 nearest human-authored papers”, not citations to executed AI discoveries. Section 3. Human leave-one-out validation gives Spearman 0.155. Section 4.4/S2.3. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- GPT-5.4 is an exception: potential impact is “comparable to subsequent human research”. Section 4.5. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors infer greater suitability for local elaboration than broad exploration. Moderate evidence for semantic concentration under these settings; low weight for universal claims about scientific impact or scaling limits. ^v1

## Summary

The study generates ideas from prior literature and compares their semantic distribution with human papers. Ideas cluster more tightly, remain nearer seeds and overlap less with later popular keywords. Potential impact is a neighborhood citation proxy rather than citations earned by implemented AI discoveries. Its human validation is weakly correlated with later citations, and GPT-5.4 has comparable potential impact on a smaller subset. Framework restrictions and published-human selection complicate comparisons. The findings support concentration under these settings, while leaving realized discovery value and future scaling unresolved.

## Key numbers

- 219,655ideas,155areas,12fields (§2).
- .554versus.599breadth,7.5%lower (§4.1).
- 20neighbors;validationSpearman.155 (§3,SM S2.3).

## Methods and limits

- No experiment execution; semantic/popularity proxies; reconstructed Co-Scientist; unequal GPTsubset.

Draft’s additional limits: Framework implementations restrict ideation; Co-Scientist is reconstructed from its description, and experiments are not executed. Published human work has selection/development advantages. Future-keyword overlap rewards historical popularity, not necessarily originality.

## Source check — 2026-10-14

- f1: verified (§2;SM S1.2). Count holds; draft omitted research from its supposed exact quotation. Use this corrected wording. 155areas/12fields,5frameworks including zero-shot. [Primary passage](https://arxiv.org/html/2605.27905v2).
- f2: verified (§4.1). Meanbreadth.554AI/.599human measuredsemanticdistance. [Primary passage](https://arxiv.org/html/2605.27905v2).
- f3: verified (§3;SM S2.3). Potentialimpact averages neighbors’ normalized citations; human leave-one-outSpearman.155. [Primary passage](https://arxiv.org/html/2605.27905v2).
- f4: verified (§4.5). GPT-5.4exception applies potentialimpactproxy, not breadth/frontiercoverage. [Primary passage](https://arxiv.org/html/2605.27905v2).

- Pin checkededition2605.27905v2; unversionedbib originaldate may differ from v2edition.
- Do not summarize as universal lower impact: GPT-5.4exception explicitly holds.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2605.27905).
- [Source edition / access route](https://arxiv.org/html/2605.27905v2).

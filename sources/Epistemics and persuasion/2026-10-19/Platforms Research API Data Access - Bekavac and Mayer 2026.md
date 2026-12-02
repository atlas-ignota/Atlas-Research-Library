---
type: "source"
kind: "paper"
title: "Platforms' Research API Data Access: What Users See vs. What Researchers can Retrieve"
author: ["Bekavac, Luka","Mayer, Simon"]
issued: "2026-06-25"
publisher: "Proceedings of the 2026 ACM Conference on Fairness, Accountability, and Transparency"
link: "https://doi.org/10.1145/3805689.3812237"
doi: "10.1145/3805689.3812237"
arxiv: "2601.12390"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Platform research data access and DSA"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Platforms' Research API Data Access: What Users See vs. What Researchers can Retrieve

**Provenance.** Full arXiv v2 PDF read in key methods, results, limitations and appendices. DOI and arXiv bibliographies verified. First title: "Auditing Meta and TikTok Research API Data Access under Article 40(12) of the Digital Services Act"; January v1 and September v2 are one work. The current note uses v2, which changes details including feed-period assignment and a weekly versus daily quota. Do not splice versions.

**Who is behind it.** Luka Bekavac and Simon Mayer, University of St. Gallen. They build social-platform observation tools and recommend broader researcher access. Their definition of public information includes browser-transmitted metadata, beyond what is visibly rendered; that is an analytic/legal position, not an adjudicated scope of Article 40(12). The paper's use of "vetted" for the public-data route must not be confused with DSC vetting under 40(4).

## Facts
- Two controlled accounts yielded "over 4000 posts collected and over 200 hours of sockpuppet-swiping" (v2 §3.1, PDF pp. 5–6). V2 assigns Instagram to 2024-07-16–11-06 and TikTok to 2025-01-08–02-25. API queries occurred March–June 2025 (§3.2, PDF p. 6). Original audit, not a representative sample of users. ^f1
- About "75% (TikTok For You feed) and 50% (Instagram Explore feed)" of sampled posts were accessible (§4, PDF p. 7). These are retrieval shares for the studied feeds and access conditions, not platform-wide content shares or an October 2026 access rate. Original comparison. ^f2
- The threshold analysis says 49.35% of sampled Instagram posts fell below 25,000 followers, 11.45% below 1,000, and 2.47% below 100 (§4.1.1 prose and visually checked Table 1, PDF pp. 7–8). The newer rule introduced "100 followers" on 2025-11-10 (p. 8). These threshold scenarios are not identical to total retrieval loss. ^f3
- For one Instagram post the browser transmitted "236 parameters", versus 100 via the API and 14 in the interface (§4.2.1, PDF p. 11; Fig. 1). The TikTok 32/186 comparison is repeated from [Sordo Ruz, Degeling and Meßmer's July 2023 work](https://tiktok-audit.com/blog/2023/the-TikTok-research-API-falls-woefully-short/), not separately read, not a new measurement by these authors. ^f4
- Meta's documented cap was "1,000 queries per rolling seven-day window", with 500,000 records and a separate 500,000 comments cap (§4.3.1, PDF p. 12). TikTok allowed 1,000 requests and 100,000 records daily. Documentation/account-experience evidence, distinct from measured missing content; consulted January 2026. ^f5

## Views
- Bekavac and Mayer recommend broader public-content scope, contextual metadata, operationally sufficient access and independent collection (§5, PDF pp. 13–14). They reason that filtered research access can produce survivorship bias; no population causal estimate is offered. ^v1

## Summary
The audit compares information delivered to controlled election-oriented accounts against platform-provided research interfaces. It finds gaps in post retrieval and in contextual metadata, then classifies restrictions into scope, metadata and operational mechanisms.

The headline loss needs a date and denominator. API querying took place in 2025; account-size rules changed afterward. Applying newer follower thresholds to the same Instagram sample reduces that particular exclusion mechanism substantially, but does not prove full retrievability. Some metadata evidence is a single-post comparison, while the prominent TikTok metadata percentage comes from prior work. The paper also uses documentation to discuss ephemeral formats that its feeds did not actually sample.

## Key numbers
- Over 4,000 posts/two accounts; retrieval approximately 75% TikTok and 50% Instagram (§§3–4).
- Instagram threshold exclusion scenarios: 49.35%, 11.45%, 2.47% (§4.1.1 prose).
- Metadata example: 236 browser/100 API/14 interface parameters (§4.2.1).

## Methods and limits
Election-oriented sockpuppets, two platforms and delayed queries; deletions and ingestion can affect availability. Meta matching is probabilistic/manual because researcher IDs differ; TikTok IDs can be queried directly (§3.2, Appendix B). Metadata meanings are partly inferred. Feed observations exclude Stories/live formats. September v2 corrects January v1 details; headline current-compliance language exceeds a pure present-day audit.

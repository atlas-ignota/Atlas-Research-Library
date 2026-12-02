---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Impact of AI Search Summaries on Website Traffic: Evidence from Google AI Overviews and Wikipedia"
author: ["Khosravi, Mehrzad","Yoganarasimhan, Hema"]
issued: "2026-02-05"
publisher: "arXiv"
arxiv: "2602.18455"
link: "https://arxiv.org/abs/2602.18455"
tier: 1
bib: "verified"
edition-read: "v6, submitted September 2, 2026; PDF cover September 4, 2026"
license: "v6 arXiv non-exclusive distribution license; broader reuse grant not verified"
---

# Impact of AI Search Summaries on Website Traffic: Evidence from Google AI Overviews and Wikipedia

**Provenance.** Full v6 main paper and key appendix qualifications read through fetch-source; v1 abstract and revision history also read. Bib verifies original preprint metadata. [v6](https://arxiv.org/abs/2602.18455v6), [v1](https://arxiv.org/abs/2602.18455v1), and [SSRN DOI 10.2139/ssrn.6164926](https://doi.org/10.2139/ssrn.6164926) are versions of this work. The revision history identifies v2 as withdrawn; later v6 is available, and bib does not mark the work retracted. V6's license grants distribution to arXiv; a general reuse grant for that edition was not verified, so no full-text reproduction was made.

**Who is behind it.** University of Washington researchers Mehrzad Khosravi and Hema Yoganarasimhan. Independent observational working paper; no peer-review publication or specific funding statement verified in the edition read.

## Facts

- The current outcome is "monthly human referrals from external search engines" (§2, p. 5), using Wikimedia's other-search clickstream channel. Original 2026 analysis of December 2023-December 2024 data. The measure pools search engines and includes users with no actual AIO exposure. ^f1
- The current abstract reports declines of "5.45% and 4.82%" for English relative to German and French, respectively (v6 abstract; §3.2, pp. 8-9). Original model estimates, not all-channel Wikipedia traffic decline or effect conditional on a displayed AI Overview. ^f2
- Samples comprise "499,927" English-German and "530,873" English-French matched article pairs (§2, p. 6). Original dataset. Counts and outcome are given in prose, avoiding flattened-table ambiguity. ^f3
- The old v1 abstract instead reports "approximately 15%" for daily traffic across 161,382 matched article-language pairs, using Hindi, Indonesian, Japanese and Portuguese controls ([v1 abstract](https://arxiv.org/abs/2602.18455v1)). Original February 2026 claim; it is superseded by a different outcome and design in v6, not an independent replication or directly comparable estimate. ^f4

## Views

- Khosravi and Yoganarasimhan interpret v6 as reduced-form effects of making AIO default in the United States. They explicitly say the design does not estimate individual-display effects, long-run content supply, consumer surplus or Wikipedia advertising losses. ^v1

## Summary

This study uses Wikipedia's multilingual structure to compare search referrals to corresponding English and control-language articles around Google's May 2024 US default rollout. The current version estimates proportional changes using Poisson pseudo-maximum likelihood, article-language and month fixed effects, and checks of pre-trends, censoring and alternative controls.

The September revision's roughly 5% result concerns monthly direct human search referrals. It differs substantially from the earlier approximately 15% daily-pageview result in outcome, control languages, sample and specification. Both versions should remain in one bibliographic note, but their figures should not be pooled.

The design proxies rollout exposure through language rather than observing a reader's country or actual AIO display. Other-search combines Google and other engines; English also has non-US users. Causal interpretation requires parallel counterfactual trends and no concurrent differential shocks. The authors test these assumptions but cannot establish exposure at the query level. They assign censored post-treatment counts conservatively and report sensitivity checks.

Claims about downstream internal visits, editor incentives and publisher economics remain mechanisms or extrapolations. The measured result is direct external-search traffic, not all traffic, a donor effect or measured Wikipedia revenue loss.

## Key numbers

V6: 5.45% and 4.82% relative search-referral declines; 499,927 and 530,873 pairs. V1: approximately 15% daily traffic under an earlier design (f1-f4).

## Methods and limits

Observational rollout difference-in-differences; language proxies geography, mixed-engine referral channel, incomplete exposure and thresholded public counts. Version changes materially affect the estimand. Full text wanted if a reuse-authorized v6 copy can be verified.

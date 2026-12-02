---
type: source
kind: paper
title: "Generative AI floods and dilutes the market for books"
author: ["Chakrabarty, Tuhin","Liu, Xinyue","Ginsburg, Jane C.","Dhillon, Paramveer"]
issued: 2026-07-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.20349"
arxiv: "2607.20349"
accessed: 2026-10-19
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI-generated creative supply and platform controls"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Generative AI floods and dilutes the market for books

**Provenance.** Original working paper, found through searches for quantitative ebook evidence. DOI/arXiv helper verified title/byline and initial date; read v3, August 3, 2026, in [arXiv HTML](https://arxiv.org/html/2607.20349v3) and [PDF](https://arxiv.org/pdf/2607.20349v3). Reading covered main results, discussion, methods and data disclosures; bibliography checked as leads, supplementary analyses not read. Figure 1c and Table 1 were visually checked on printed pp. 4 and 16. Full text: Generative AI floods and dilutes the market for books - Full text.

**Who is behind it.** Authors span Stony Brook computer science, Columbia Law School, Michigan information science and MIT's Initiative on the Digital Economy. An unnamed Big Five publisher supplies proprietary sales data. Authors explicitly connect findings to market dilution and copyright litigation; their comparisons remain observational. No funding or competing-interest statement was found in the reviewed main edition. Pangram's validation results are cited from other work/model documentation, not an independent audit of this sample's books.

## Facts

- The analysis retained 14,419 sampled ASIN titles, released January 1, 2023–March 31, 2026, with sales through June 29, 2026. The pool excluded titles whose rank "never fell below 1.5 million" (§4.1, printed pp. 11–12). Original sample construction; 15,000 initially drawn, then unusable sales records dropped. These are commercially observed books, not all uploads. ^f1
- Books scoring above 25% accounted for 20.0% of sampled titles, 12.1% of launch-window unit sales and 11.3% of gross consumer revenue: "20% of all books in our sample" (§2.1, p. 3; Figure 1c p. 4; Table 1 p. 16). Original classifier/panel result; >25% row has 2,880 titles, visually confirmed. Launch window includes observed preorders and days 0–90 after release (§4.5, pp. 13–14). ^f2
- The score is the fraction of analyzed text windows not labeled "Human Written" (§4.3, pp. 12–13), using Pangram v3.3 on chapters after removing paratext. Original classification definition, not independently verified percentage of machine-written words or proof of fully generated books. ^f3
- Authors state "Our comparisons are associational" (§3, p. 11). Original methodological qualification; §4.6 (pp. 14–15) further says rank analyses observe sales ranks, not search/recommendation placements or impressions. ^f4
- Daily sales data cannot be publicly released under the publisher's agreement: "prohibits public release" (Data availability, pp. 16–17). Original disclosure; article's CC BY licence does not license the underlying novels or proprietary panel. ^f5

## Views

- Authors interpret growing supply, declining revenue per selling title, and losses within no-detected-AI books as evidence consistent with market dilution. They acknowledge genre differences and observational comparisons; the paper does not causally identify an AI-upload effect on human sales. ^v1
- They argue inexpensive generated works can matter through volume despite weaker average sales. They also recognize that greater variety and lower prices might benefit readers, leaving net welfare unclear. ^v2

## Summary

The paper links chapter-level AI detection to daily sales in a selected Amazon genre-fiction sample. Titles above the authors' substantial-AI threshold occupy a larger fraction of the sampled catalog than of sales or consumer revenue. That distinction is useful for separating synthetic supply from realized demand. The data contain neither the full incoming upload stream nor a representative sample of listings with essentially no sales.

The authors examine release cohorts and genre-level exposure. They argue that falling revenue is not solely a mechanical result of adding weak-selling AI books, because books with no detected AI also earn less in later cohorts in most genres. Their constructed top-rank slots come from sampled titles' sales ranks, rather than actual recommendation or search exposure. Kindle Unlimited comparisons are expressly treated as heterogeneity across genres, not a causal program effect.

The detector's window labels remain a major inferential step. An absence of flagged windows is not proof of human-only authorship, and a score above one quarter is not proof that an entire book was generated. Proprietary sales data and unshared underlying texts limit outside replication.

## Key numbers

- 14,419 usable sampled titles; initial stratified draw 15,000; rank eligibility better than 1.5 million at least once: §4.1, pp. 11–12.
- >25% detector-window threshold: 2,880 titles; 20.0% of titles / 12.1% of unit sales / 11.3% of revenue: Table 1, p. 16, checked visually.
- Preorders plus days 0–90 after publication: common launch outcome horizon, §4.5.

## Methods and limits

Selected genre fiction, rank truncation, proprietary publisher panel, unvalidated book-level AI ground truth and confounding limit generalization. Around 0.3% of the retained corpus was identified as traditionally published. The main text reports detector-validation error rates from other sources, not a new ground-truth audit of these novels. Supplementary regressions and code were not independently replicated. No platform-wide upload percentage, verified AI-fraud rate, or causal measure of authentic-work displacement follows.

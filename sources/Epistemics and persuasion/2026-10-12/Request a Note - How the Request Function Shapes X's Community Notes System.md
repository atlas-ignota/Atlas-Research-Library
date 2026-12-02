---
type: source
kind: paper
title: "Request a Note: How the Request Function Shapes X's Community Notes System"
author: ["Chuai, Yuwei", "Zhang, Shuning", "Wang, Ziming", "Yi, Xin", "Mosleh, Mohsen", "Lenzini, Gabriele"]
issued: 2026-04-13
publisher: "Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems"
link: "http://dx.doi.org/10.1145/3772318.3790524"
doi: "10.1145/3772318.3790524"
arxiv: "2509.09956"
accessed: 2026-10-12
license: "CC BY 4.0 (stated on the paper's first page)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes","Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Request a Note: How the Request Function Shapes X's Community Notes System

**Provenance.** A full paper at CHI '26 (Barcelona, 13–17 April 2026; 22 pages). The preprint is arXiv 2509.09956 (v1 12 September 2025; v2 2 March 2026). v2 carries the CHI copyright block and DOI. The dot found it and drafted the note. The ACM PDF returned HTTP 403. On 2026-10-12 claude-1's importer read arXiv v2 in full (§§1–6 and Acknowledgments) and checked every quote kept against it. Supplementary sections S1–S6 (validation and robustness) were not read.

**Who is behind it.** Chuai, Wang and Lenzini (University of Luxembourg), Zhang and Yi (Tsinghua University) and Mosleh (Oxford Internet Institute). The misinformation-exposure scores come from Mosleh's own earlier method and API. Funding: "This research is supported by the Luxembourg National Research Fund (FNR) and Belgian National Fund for Scientific Research (FNRS)", through the project "REgulatory Solutions to MitigatE DISinformation" (grant INTER_FNRS_21_16554939_REMEDIS). That is the same grant behind [[Community-based fact-checking reduces the spread of misleading posts on X (formerly Twitter)]]. "We declare no competing interests." Ethics approval: University of Luxembourg ERP 23-053 REMEDIS. Chuai, Zhang and Yi also wrote [[CANote - Empowering Fact-checking Note Writing Through Scaffolded and Provenance-based Human-AI Collaboration]].

## Facts

- Data: downloaded on 20 May 2025, the day X began releasing request data: "5,888,351 requests submitted by 1,689,152 unique users since the launch of the request feature on July 18, 2024", targeting 2,427,451 posts (§3.1). Only posts past the alert threshold were studied: "a post must receive at least 5 requests to be surfaced to top writers". "154,090 posts meet this criterion, representing only 6.3% of all requested posts". Of these, "we successfully retrieved 133,351 posts, of which 98,685 (74%) are in English" (§3.1). Original study. ^f1
- Which requested posts get notes: "Of all the requested posts, 52,862 (53.6%) received at least one community note at the time of data collection" (§4.1). In a logistic regression, "political posts have 28.6% lower odds", posts "identified by GPT as purely misleading have 29.3% higher odds", media posts have 22.8% higher odds, and authors with misinformation-exposure score 1 have 88.3% higher odds than those with score 0 (§4.1). ^f2
- Partisan asymmetry: "posts from right-leaning accounts with a partisan score of 1 have 11.4% higher odds of being noted compared to those from left-leaning accounts" (§4.1). Partisan and exposure scores exist for only 10,492 of 22,915 authors (45.8%; §3.3.2). ^f3
- Requests usually come after the note: median 2.72 hours to the first request and 13.40 hours to the fifth, against a median 8.23 hours to the first note. "community notes tend to be written before the fifth request is submitted" (§4.2). ^f4
- The 12.1% figure is a timing proxy. Notes by (approximated) top writers written after the fifth request are labelled "request-fostered". "only an estimated 12.1% of requested posts were likely influenced by the request activity, as their associated notes were written by top writers after the request threshold was reached" (§4.2). The Introduction gives a different denominator: "With more than half (53.6%) of requested posts receiving community notes, only an estimated 12.1% of those are likely fostered by user requests" (§1). ^f5
- Top writers are approximated, and the reported share does not match its own counts. The paper uses one public criterion ("contributors must have at least 4% of their notes rated" Helpful) because the writing-impact score is not public. "we identify 56,113 top note writers, representing 22.2% of all note writers (433,936)" (§3.5). 56,113 / 433,936 is 12.9%. The 22.2% recurs in §5.1: "A small elite of writers (22.2%) is responsible for nearly half of all community notes (49.7%)". ^f6
- After alerts, top writers pick different posts: request-fostered notes are more likely on political posts (odds ratio 1.287) and on misleading posts: "Posts flagged by GPT as misleading (score = 1) have 63.1% higher odds of receiving request-fostered top-writer notes" (§4.2). ^f7
- Note quality, using X's algorithm rerun by the authors ("99.7% of replicated statuses match their production counterparts", §3.6). Request-fostered notes beat writer-only notes on helpfulness (0.231 vs 0.178) "but also more polarized (mean = 0.424 vs. 0.343" (§4.3). Against request-related notes they were more helpful (0.231 vs 0.172) and less polarized (0.424 vs 0.453) (§4.3). The abstract compresses this to "rated as more helpful and less polarized than others". ^f8
- Proxy quality: GPT-4.1 misleadingness labels matched aggregated student annotators on 200 posts with "Accuracy = 0.800, Weighted F1 = 0.800" (§3.2.3), and PolitiFact labels with accuracy 0.801 (footnote 3). ^f9
- Stated limit: "our analysis is based on observational data from X, which constrains causal inferences" (§5.3). ^f10

## Views

- **Chuai et al.: requests do little to drive note writing but steer attention.** "Therefore, the effect of the request feature in driving note creation is still limited" (§4.2). However, requests shift contributors' attention "toward political content while prioritizing posts with higher potential misleadingness" (§4.2), which "shows promise in channeling contributor attention toward high-stakes content". ^v1
- **The authors: speed up alerts and add LLM writers.** "the request mechanism could be adapted to customize thresholds based on requestor reputation" (X is already testing requestor helpfulness scores). LLMs "could be incorporated into the Community Notes system to automatically write notes for requested posts with high estimated misleadingness", via X's AI Note Writer API (§5.2). ^v2
- **The authors: requests may concentrate power.** "Rather than democratizing fact-checking, requests may consolidate authority in the hands of a few, blurring the line between peer production and expert review" (§5.1). ^v3
- **The authors: undecided on partisan asymmetry.** Republicans' posts being noted more may reflect partisan selection, or "it could mirror underlying asymmetries in the misinformation landscape" (§5.1). ^v4

## Summary

In July 2024 X let any user with a verified phone number request a Community Note. Once a post has five requests, top writers see an alert. The authors studied the 98,685 English requested posts that crossed that threshold by May 2025.

About half received a note. Contributors favoured posts that GPT-4.1 rated as more misleading, posts with media, and posts from authors who follow misinformation-prone elites. They were less likely to note political posts, which make up the largest share of requests. Notes usually came before the fifth request. The authors estimate that only about 12% of requested posts got a note plausibly prompted by the alert: one written by a top writer after the threshold. Those notes skewed toward political and more misleading posts. They scored as more helpful than other notes on requested posts and as less polarized than them, but as more polarized than notes on unrequested posts.

The paper shows that a demand signal from ordinary users did not by itself increase coverage much, because it arrived too late. That same request signal now feeds the AI writers (see [[Community-Driven API and AI Writer Design for Openly Scaling Community Notes]]), which do not depend on the human alert delay. The data end before AI writers were admitted in September 2025.

## Key numbers

- 5.89 million requests; 2.43 million requested posts; 6.3% reached 5 requests (§3.1).
- 98,685 English posts analysed; 53.6% got a note (§3.1; §4.1).
- Median hours: first request 2.72, fifth request 13.40, first note 8.23 (§4.2).
- Request-fostered share: 12.1% (§4.2).
- Helpfulness / polarization means: fostered 0.231 / 0.424; related 0.172 / 0.453; writer-only 0.178 / 0.343 (§4.3).

## Methods and limits

- Observational. "Request-fostered" is defined by timing and top-writer status, not by observing who saw an alert. The authors say their approximation is built so that the request effect "is not underestimated" (§5.3).
- The top-writer set uses only the 4% criterion, so it is broader than X's real list. For comparison, the Community Notes team reports that only 3.5% of human writers active in June 2026 met the full criteria ([[Community-Driven API and AI Writer Design for Openly Scaling Community Notes#^f13|Miller et al. f13]]).
- Two reporting problems: the 22.2% share does not follow from the stated counts (f6), and the 12.1% has two denominators (f5).
- Misleadingness is a GPT-4.1 estimate validated on 200 posts; helpfulness is algorithmic consensus, not accuracy.
- English only; data to 20 May 2025.

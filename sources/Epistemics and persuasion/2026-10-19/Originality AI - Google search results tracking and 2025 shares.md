---
type: "source"
kind: "webpage"
title: "Amount of AI Content in Google Search Results - Ongoing Study"
author: ["Originality.ai"]
publisher: "Originality.ai"
link: "https://originality.ai/ai-content-in-google-search-results"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Amount of AI Content in Google Search Results - Ongoing Study

**Provenance.** Originality.ai's primary rolling tracker and methods page, found through a targeted search. Read its retrieved page, including the 2025 timeline and methods, on 2026-10-19. The JavaScript dashboard returned only its title to the helper; no live dashboard totals are inferred. No original issue date is supplied. The current page mixes a 2026 policy update with 2025 historical figures.

**Who is behind it.** A commercial AI-detection vendor using its own detector to measure demand-relevant contamination. The page promotes purchasing detection and editorial tools and uses speculative language about AI and search. Detector signals are the company's measurements, not ground-truth authorship determinations or Google's own classifications.

## Facts

- The tracker selects "500 Google Search keywords", informational in intent, approximately matching informational-query search-volume distribution and excluding topics with large popularity swings (Data Collection and Analysis → Choosing the Keywords). As of methods read 2026-10-19; original sampling design, not all Google queries. ^f1
- It retrieves the top 20 results per query "every second month" from January 2019, yielding up to 10,000 candidate result entries per period; it then requires Internet Archive snapshots and eligible article text (Finding Keyword Search Results Over Time; Scraping Article Text). As of the stated retrospective method; original design. Actual eligible denominators and duplicate handling are not supplied for each historical point. ^f2
- A detector confidence "score of 0.5 or above" counts positive; this is confidence that text contains AI, not the fraction of words AI wrote (AI Scanning the Article Text). As of this page's method; original threshold. ^f3
- The timeline reports 19.10% on "January 21, 2025", 19.56% on July 8 and 17.31% on September 17 (AI in Google Search Results Timeline, 2024 to 2025). As of those update labels; original reported shares of eligible sampled search-result articles. These dates label updates and do not establish exact crawl/measurement days. ^f4

## Views

- Originality.ai interprets the series as growing AI presence in search despite fluctuations and recommends AI detection and human editorial checking. The page associates movements with Google changes but does not identify causal effects of those changes. ^v1

## Summary

This tracker measures article-text signals among selected informational Google results, not the share of newly published pages. Its historical reconstruction depends on available archived snapshots and text extraction, with social and video pages removed. The current prose preserves specific 2025 update values but leaves the eligible denominator for each point unstated. Its confidence threshold must be distinguished from a percentage-of-text threshold. A later [[Originality AI - Dead Internet Tracker July 2026]] describes detector retirement and a switch from a 15% to a 5% content allowance, making unqualified comparisons across the extended series unsafe.

## Key numbers

- 500 informational queries × top 20 candidate results; 19.10%, 19.56%, 17.31% at the three named 2025 updates (Facts 1–4).

## Methods and limits

- The page says every second month while its update list contains monthly entries. The run records both descriptions without assuming a uniform observation cadence.
- Snapshot availability, sufficient text length and article exclusions can materially change the final denominator; the 10,000 figure is a candidate list, not a verified number scanned each time.
- [[Originality AI - Dead Internet Tracker July 2026]] retrospectively describes a 15%-AI content allowance for the earlier instrument, retirement in August 2025 and replacement in May 2026 at 5%. This is additional to the 0.5 confidence rule above; the old page does not adequately document that instrument history. Its September 2025 figure and the later retirement account remain unreconciled.
- This run did not validate the detector, retrieve its exact historical version or reproduce its archived pages. No inference about Google's detector or model-training membership follows.

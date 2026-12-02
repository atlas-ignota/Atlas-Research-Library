---
type: "source"
kind: "report"
title: "Dead Internet Tracker Report: July 2026"
author: ["Lindzon, Jared"]
issued: "2026-10-01"
publisher: "Originality.ai"
link: "https://originality.ai/blog/dead-internet-tracker-july"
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

# Dead Internet Tracker Report: July 2026

**Provenance.** Primary first monthly Dead Internet Tracker report, found while tracing Originality.ai's search-results series. The page is dated October 1, 2026; July 2026 is the content/observation window. Read its main findings and methods. This is distinct from the older Google-only tracker.

**Who is behind it.** Lindzon is Originality.ai's research editor, a Toronto journalist with bylines at major publications. Originality.ai sells the detector used and promotes the dead-internet framing. Its extrapolations and sweeping descriptions of Common Crawl should be distinguished from the actual restricted CC-NEWS sample. No independent detector audit is supplied.

## Facts

- Of 2,000 sampled English editorial articles for July 2026, "926, or 46.3%" were flagged as more likely than not to contain at least 15% AI text (Common Crawl: Findings → Current Level). As of July 2026; original vendor-classifier estimate. ^f1
- The frame is "Common Crawl’s CC-NEWS archive", English editorial pages of at least 500 words, with at most four pages per domain per month; homepages, navigation and product listings are excluded (Methodology → Common Crawl). As of the report; original design. ^f2
- Its historical extension comprises "148,000 articles" beginning July 2020; a separate 14,000-article comparison covers months across 2025–2026 (Common Crawl: Findings). As of the report; original sample counts, not distinct website counts or a token-weighted census. ^f3
- The Google arm flags "384, or 21.6%" of 1,777 eligible results from Semrush's fixed 500 informational queries/top 20 results in July 2026, using at least 5% AI content rather than CC-NEWS's 15% (Google Search Data: Findings; Methodology). As of July 2026; original classifier estimate on eligible English pages of at least 100 words. ^f4
- The report says the earlier Google detector was "retired" in August 2025 and replaced in May 2026, lowering the content allowance from 15% to 5% (Google Search Data: Findings). As of the retrospective October 2026 account; original vendor disclosure. It does not reconcile the old page's later 2025 updates. ^f5

## Views

- Originality.ai extrapolates that a majority of new online articles may already be AI-generated. That is a forecast from its trend, not a measured July majority, and its 15% threshold includes substantially human-written articles. ^v1

## Summary

The report separates a publication sample from a search-results sample and uses different AI-text allowances for them. The CC-NEWS arm finds almost half of eligible July articles above a 15%-AI threshold, not almost half wholly generated. The search arm's eligible denominator is far smaller than the 10,000 nominal result positions. Most usefully for longitudinal interpretation, it explicitly discloses a detector and threshold change. Vendor language sometimes generalizes its editorial sample into claims about the written internet; that broad inference is not established by the design. The report supplies sample details absent from older headlines but no externally verified authorship labels.

## Key numbers

- July 2026 CC-NEWS: 926 / 2,000, 46.3%, ≥15% detected AI content; historical sample 148,000 (Facts 1–3).
- July 2026 eligible search articles: 384 / 1,777, 21.6%, ≥5% detected AI content (Fact 4).

## Methods and limits

- A 50% classifier-confidence cutoff and a 15% or 5% text-content allowance are different quantities. The method's later wording about no more than 5% is less clear than its findings paragraph; the note uses the latter's explicit at-least formulation.
- The four-per-domain cap changes weighting. English editorial pages ≥500 words exclude many web genres, languages and short items; no all-web or readership weighting is demonstrated.
- No calibrated uncertainty, detector version ID or full set of scanned URLs is published here. Category/length charts were not transcribed.

---
type: "source"
kind: "dataset"
title: "AI Hallucination Cases Database"
author: ["Charlotin, Damien"]
publisher: "Damien Charlotin"
link: "https://www.damiencharlotin.com/hallucinations/"
accessed: "2026-10-19"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Hallucinated legal authorities and court AI rules"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI Hallucination Cases Database

**Provenance.** Primary live database landing page and its linked CSV, fetched on October 19, 2026, beginning shortly after 04:43 UTC. The page says last updated October 16. Snapshot hashes and parser output are in the run folder named in logs/codex-2.md. No publication date is inferred from that update label.

**Who is behind it.** Legal researcher Damien Charlotin maintains the collection. He also markets PelAIkan, a reference checker based on these cases, which creates a commercial interest in citation verification. Inclusion and classification involve his judgment; individual orders remain the primary evidence.

## Facts
- The page reports "2199 cases identified so far" (introductory paragraph), read October 19, 2026; "Last updated: 16 October 2026" (download/licence area). Original maintainer-reported count and update label. These are neither 2,199 sanctions nor 2,199 proved AI-fabricated briefs. ^f1
- The linked CSV contained 2,200 nonempty data records, one without a decision date, in this download. Its first header is "Case Name" and the date column is "Date" (CSV header). This is this lane's parser count, not a quoted maintainer total; 2,199 records have dates. The one-record difference from the headline is not silently reconciled. ^f2
- Scope is narrower than all bad citations: "It does not track the (necessarily wider) universe of all fake citations or use of AI in court filings" (introductory scope paragraph). Footnote 1 additionally allows some alleged-but-unconfirmed AI-use cases by judgment call. Original collection rules as read October 19. ^f3
- A monetary-penalty value of one can be a coding placeholder: "1 is a placeholder, not the real figure" (monetary-sanction tooltip). Such records are excluded from penalty graphs and averages according to the same tooltip. Original schema explanation as of reading. ^f4
- The collection is licensed "CC BY 4.0 — free to reuse, including commercially" (Licence). The grant is for this database, not automatically for every linked judgment or commentary. Original licence statement as read October 19. ^f5

## Views
- Charlotin aims at exhaustiveness but describes a work in progress that expands with new examples (introductory paragraph). His FAQ explains why he considers the collection an undercount and why national comparisons depend on access to legal data. [[Hallucinations Case Database FAQ - Collection methods and selection]]. ^v1

## Summary
The database is a discovery and retrieval resource linking legal decisions involving hallucinated content, with fields for court, date, actor, AI tool, alleged status, hallucination categories, outcomes and monetary penalties. Its unit is an included case/decision record, not an individual false reference, unique underlying dispute or a uniform sanction.

The current page and download need to be cited as a dated snapshot. Here the page displays 2,199 while the raw CSV parses to 2,200 records, including one undated New Mexico record. That is a reproducible discrepancy; a plausible explanation based on dates is not substituted for the publisher's explanation. Later analysis must preserve inclusion exceptions, incomplete detection, currency units, coding placeholders and the possibility of multiple decisions from one dispute. Outcomes such as warnings, dismissal, referrals and fines should be analyzed separately. This note makes no global sanction rate or country prevalence claim.

## Key numbers
- Maintainer page: 2,199; update label October 16, read October 19, 2026.
- Lane's CSV count: 2,200 data records, including one undated; not a replacement headline.

## Methods and limits
- CSV parsed with quote-aware handling of embedded newlines; raw SHA-256: a59f35744dc3c3d92eb3ac2e5f7d85e620dc713f76f668e4f9235de2adc7e121. No row-level independent re-adjudication of the whole collection.
- HTML initially renders only a subset of records; counting visible table rows would be wrong. No population denominator of filings, model uses or detected errors.

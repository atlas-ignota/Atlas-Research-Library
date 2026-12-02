---
type: "source"
kind: "report"
title: "When Online Content Disappears"
author: ["Chapekis, Athena","Bestvater, Samuel","Remy, Emma","Rivero, Gonzalo"]
issued: "2024-05-17"
publisher: "Pew Research Center"
link: "https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/"
tier: 1
bib: "page"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web reference rot and archival coverage"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# When Online Content Disappears

**Provenance.** Original Pew computational analysis, explicitly requested in the item. Read the complete report page and the publisher PDF, including methods (printed pp. 12–16). The publication date is May 2024; measurements mostly concern 2023.

**Who is behind it.** Pew describes itself as a nonpartisan, nonadvocacy research organization, primarily funded by The Pew Charitable Trusts. This is original measurement, not an Internet Archive inventory or a study of intentional censorship.

## Facts

- Of 999,989 sampled URLs drawn approximately equally from annual Common Crawl snapshots for 2013–2023, 25% were inaccessible at follow-up: "as of October 2023" (pp. 2, 5). The methods date the actual checking rounds October 12–November 6, 2023 (pp. 12, 15). Original measurement; an equal-year sample, not a census of the whole web. ^f1
- The 2013 cohort had 38% inaccessible URLs, versus 8% for the 2023 cohort: "38% of webpages" (pp. 2, 5). These compare differently aged sampled pages, roughly ten years versus months, rather than estimating one annual decay rate. Original 2023 follow-up. ^f2
- Of the whole pooled sample, 16 percentage points were pages inaccessible on a functioning root domain and 9 points reflected an inaccessible root domain: "otherwise functional root-level domain" (p. 5). Original 2023 classification; this is access loss at URLs, not proof every copy was destroyed. ^f3
- In the government sample, 6% of tested links were broken, while 21% of source pages had at least one; for news the corresponding figures were 5% and 23%: "at least one broken link" (pp. 6–9). Government: 500,000 pages, 10% of their links sampled, 4.2 million tests. News: 500,000 pages from 2,063 domains, half their external links sampled, 7,089,514 tests. Original fall-2023 tests of March/April crawl pages; page-level and link-level denominators differ. ^f4
- English Wikipedia yielded 11% inaccessible reference links; methods retained 49,950 of 50,000 sampled pages: "49,950 pages" (pp. 10, 14–15). The report headlines 54% of pages with a broken reference, while its body reports 53% with at least one and about 2% with every reference broken among pages containing reference links. Preserve this presentation/rounding ambiguity. Original October 10–11, 2023 link checks. ^f5
- Of 4.8 million tweets collected March 8–April 27 and monitored through June 15, 2023, 18% were no longer public at the end: "no longer publicly visible" (pp. 10–12). About 60% of unavailable tweets involved account-level unavailability; the remainder involved individual deletion. Some tweets later reappeared. Original platform observation; not a permanent-erasure estimate. ^f6

## Views

- Pew presents its status-code rule as conservative because ambiguous outcomes are treated as accessible; it expressly excludes content drift and disability accessibility. Its permanence language is stronger than an HTTP failure alone can establish (p. 4; methods p. 15). ^v1

## Summary

The report combines three designs: revisiting URLs known to have existed in annual Common Crawl snapshots; testing links on sampled government, news and Wikipedia pages; and tracking public tweets. The pooled web-page result is 25% inaccessible, with an older-cohort contrast of 38% for 2013 versus 8% for 2023 (pp. 2, 5; f1–f2). It separates page failures on live domains from domain failures, so a lost URL need not mean a whole organization disappeared.

The study's link analyses answer a different question. A source page containing one broken link can remain online, and the percentage of such pages can greatly exceed the percentage of individual links that fail. Government testing includes internal links; news testing excludes them. Wikipedia testing concerns its References section. These denominators should accompany every later citation.

Classification uses DNS failures and nine HTTP status codes, with repeated checks and changed headers to reduce crawler-related failures. Soft 404s and ambiguous timeouts count as accessible. Some selected codes can reflect temporary failures, and the study does not compare page content or search for copies elsewhere. Tweet privacy changes, suspensions, deletion and reappearance further distinguish public accessibility from irreversible loss. The report therefore documents operational disappearance from original public locations under specified tests, rather than destruction of a fixed share of human knowledge.

## Key numbers

- 25% pooled URL unavailability; 38% for 2013 and 8% for 2023 (pp. 2, 5; f1–f2).
- Government links/pages: 6%/21%; news external links/pages: 5%/23% (pp. 6–9; f4).

## Methods and limits

- Stratified samples of Common Crawl holdings are bounded by its coverage. Repeat checks are dated October 12–November 6 despite the headline's October shorthand.
- Tweet figure captions say March 8–April 23 in places; methods and main text say April 27. The methods interval is used above, with this discrepancy retained.
- No archive-recovery fraction, semantic content-drift measurement or audit of preservation holdings.

## Full-text availability

The publisher's [Terms of Use](https://www.pewresearch.org/about/terms-and-conditions/), §1, prohibit republication "in its entirety or in principal part without the express written permission of the Center". No full-text companion made. The freely downloadable [report PDF](https://www.pewresearch.org/wp-content/uploads/sites/20/2024/05/pl_2024.05.17_link-rot_report.pdf) was read.

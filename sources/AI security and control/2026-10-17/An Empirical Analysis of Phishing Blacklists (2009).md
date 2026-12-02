---
type: "source"
kind: "paper"
title: "An Empirical Analysis of Phishing Blacklists"
author: ["Sheng, Steve", "Wardman, Brad", "Warner, Gary", "Cranor, Lorrie Faith", "Hong, Jason", "Zhang, Chengshan"]
issued: 2009-07-16
publisher: "Sixth Conference on Email and Anti-Spam (CEAS 2009)"
link: "https://www.cs.cmu.edu/~jasonh/publications/ceas2009-testbed-final.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Blocking errors, appeals and service restoration"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An Empirical Analysis of Phishing Blacklists

**Provenance.** Read the author-hosted final paper, particularly abstract and §4.3, after following blocklist literature backward. Conference/date checked on p. 1. Indexed copies differ; this note pins the named final PDF.

**Who is behind it.** Carnegie Mellon and University of Alabama phishing researchers test commercial browser/toolbars. This is a researcher-designed benchmark, not a vendor's administrative error or appeal ledger.

## Facts

- The abstract describes "15,345 legitimate URLs" and no mislabeling. Body §4.3 instead explicitly reports "one instance where a malware website was labeled as a phish" by Firefox (p. 6). Original tests associated with August/December 2008 data; this is a category error affecting malware, not a demonstrated innocent site's removal. ^f1
- Body sample components are "2,464 URLs" from login searches, 851 verified nonphishing APWG URLs and 10,000 UAB nonphishing URLs (§4.3, p. 6). They sum to 13,315, not the headline 15,345; APWG counts elsewhere alternate between 1,015 and 1,012. The discrepancy is in the source, unresolved here. ^f2
- For the 10,000 UAB URLs, researchers "did not ﬁnd any false positives"; they also report no phishing mislabels among login sites (§4.3). Researchers manually checked suspicious examples. This is false positives within a selected nonphishing sample, not the proportion of blocklisted sites found innocent; no delisting clock is reported. ^f3

## Views

- Authors conclude phishing blocklists have near-zero false positives in their tests. They contrast a prior 2.62% Google-list estimate but criticize its insufficiently explained validation method (§4.3). That earlier original was not recovered in this run. ^v1

## Summary

This study is useful counterweight to high-error anecdotes. Its test set was designed to expose mistaken phishing labels on login pages and nonphishing URLs from likely feed sources. The reported outcome was few such errors. However, the final PDF's inconsistent denominator and its abstract's failure to mention the malware-as-phishing exception prevent a clean zero-over-N estimate.

The study concerns browser warnings and detection, not domain seizure. Benign-sample specificity differs from the share of listings wrong, and no observed restoration interval follows the one mislabeled malware site. Retain both the favorable finding and the counting limitation.

## Key numbers

Claimed 15,345 test URLs; component total 13,315; one malware/phishing category error (^f1–^f2). Do not publish a reconciled error percentage without resolving these discrepancies.

## Methods and limits

Selected test URLs, historic 2008 tools/data and potentially changing vendor feeds; no representative all-listings audit. No appeal, adjudication or recovery cohort. Differences in indexed editions warrant source pinning.

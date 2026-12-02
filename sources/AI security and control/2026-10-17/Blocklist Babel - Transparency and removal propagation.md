---
type: "source"
kind: "paper"
title: "Blocklist Babel: On the Transparency and Dynamics of Open Source Blocklisting"
author: ["Feal, Álvaro", "Vallina, Pelayo", "Gamba, Julien", "Pastrana, Sergio", "Nappa, Antonio", "Hohlfeld, Oliver", "Vallina-Rodriguez, Narseo", "Tapiador, Juan"]
issued: 2021-06
publisher: "IEEE Transactions on Network and Service Management"
link: "http://dx.doi.org/10.1109/TNSM.2021.3075552"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Blocking errors, appeals and service restoration"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
doi: "10.1109/tnsm.2021.3075552"
status: "unreviewed"
standing: "noncanonical"
---

# Blocklist Babel: On the Transparency and Dynamics of Open Source Blocklisting

**Provenance.** Read the IMDEA-hosted 16-page paper, following removal-latency searches. [PDF](https://dspace.networks.imdea.org/bitstream/handle/20.500.12761/958/paper.pdf?isAllowed=y&sequence=1). DOI helper verified metadata; Feal's accent follows the document byline. A repository postprint cover says permission is required for redistribution; no full text made.

**Who is behind it.** Academic network/security team at IMDEA, UC3M, ICSI/Berkeley and BTU. Funding includes German/Spanish public bodies and Google (acknowledgments). No provider-wide accuracy audit is claimed.

## Facts

- Dataset includes "2,093 feeds from 69 providers" (§III, p. 3), crawled every eight hours August 7, 2019–February 13, 2020 (p. 4). Original observations; more than 13.5 million distinct records. Open feeds include differing purposes, including anonymity lists. ^f1
- In removal propagation, "AlienVault takes, on average, 31 crawls (around 10 days)" after a preceding list removes a record; Firehol takes about one day; NiX Spam about eight hours (§VIII.A.2, p. 10). Original December 2019–January 2020 analysis. These are inter-list lags, not elapsed time from a confirmed mistake or appeal. ^f2
- "over 30% of blocklists remain unchanged" during observation; of updated lists, 12% only added entries (§VI, pp. 6–7). Original list-liveness measures; static lists need not be false, and deletions need not be corrections. ^f3
- Authors say missing ground truth makes it "impossible to study" whether inclusion was correct (Introduction, p. 2). No independently adjudicated false-positive prevalence is supplied. ^f4

## Views

- Authors recommend documented purpose, collection, labeling and sanitization. They warn that a reputation/history feed reused for blocking can spread inappropriate entries through downstream lists (pp. 10, 12–13). This is a mechanism and transparency assessment, not a measured error-rate comparison. ^v1

## Summary

The study maps an unusually broad set of public threat feeds and shows why removal is a separate ecosystem problem. Successor lists can continue carrying an entry long after a preceding list deletes it. Their clocks differ considerably, and consumers may repurpose a feed whose original purpose was historical reputation rather than current blocking.

The measured lag begins at another list's removal, not at detection of an error. Different providers could independently observe behavior or apply different retention rules. Nor is all listed material malicious: some feeds identify Tor or other categories useful for more complex filtering. Therefore the ten-day example cannot be treated as a typical time to undo wrongful enforcement. It establishes a propagation mechanism and observed delay, with accuracy left unresolved.

## Key numbers

2,093 feeds, 69 providers; eight-hour resolution; illustrative removal lags approximately ten days, one day and eight hours (^f1–^f2).

## Methods and limits

Snowball discovery of public feeds; excludes restricted commercial APIs. Eight-hour resolution misses faster changes. Cross-list precedence does not prove copying. No content-level ground truth or confirmed-error appeal cohort. Repository cover: "Permission from IEEE must be obtained" for redistribution to servers/lists; full text unavailable.

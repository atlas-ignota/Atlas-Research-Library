---
type: "source"
kind: "paper"
title: "Constellation: automated discovery of service and host dependencies in networked systems"
author: ["Barham, Paul", "Black, Richard", "Goldszmidt, Moises", "Isaacs, Rebecca", "MacCormick, John", "Mortier, Richard", "Simma, Aleksandr"]
issued: "2008-04"
publisher: "Microsoft Research"
link: "https://www.microsoft.com/en-us/research/?p=146409"
report-number: "MSR-TR-2008-67"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Constellation: automated discovery of service and host dependencies in networked systems

**Provenance.** MSR-TR-2008-67, found through early dependency-discovery citations. Read the [April 2008 technical report](https://www.microsoft.com/en-us/research/wp-content/uploads/2008/04/tr-2008-67.pdf), especially §§4–5 and 7; Table 2 visually checked on p.9. Microsoft's catalogue also lists a later conference entry under this title; that edition was not read. No separate note is made for it.

**Who is behind it.** Microsoft Research systems and machine-learning researchers, with MacCormick subsequently at Dickinson and Simma at Berkeley. They evaluate their own method in one research-site enterprise trace. No funding statement located in the read report.

## Facts

- The labeled experiment uses "forwarded HTTP trafﬁc" at a caching proxy (§5, p.8), with payload inspection matching requests. A one-hour subset of a 3.5-week 2005 trace was filtered so each of 95 clients used only four or five of nine upstream proxies; otherwise almost every pair would be a true dependency. Original constructed evaluation subset. ^f1
- Table 2's "Precision/Recall" results (p.9) are below, visually checked against the PDF. These score channel correlations in that HTTP proxy subset, not arbitrary enterprise dependency completeness. Original 2005 data, April 2008 report. ^f2

| Observation | Target FDR | Precision | Recall | Actual FDR |
|---|---:|---:|---:|---:|
| 5 minutes | 5% | 97.6% | 88.1% | 2.4% |
| 5 minutes | 10% | 97.2% | 89.5% | 2.8% |
| 1 hour | 5% | 97.1% | 91.3% | 2.9% |
| 1 hour | 10% | 96.6% | 92.1% | 3.4% |

- Qualitative DNS-to-HTTP correlation appeared for 47% of HTTP-using clients over one hour and 83% over 24 hours (§6.1). Authors explain the difference by "client-side caching". This is prevalence of detected correlations, not independently measured recall. Original observation. ^f3

## Views

- Barham and coauthors advocate fitting Continuous Time Noisy-Or models and applying hypothesis tests plus false-discovery-rate control instead of a universal co-occurrence threshold. Reasoning: considering competing inputs and fitted delay distributions reduces accidental correlations; statistical confidence pertains to model assumptions and expected false discoveries, not unseen dependencies (§4). ^v1

## Summary

Constellation fits input/output traffic models per host and traverses their correlations to construct a network-wide graph. The report provides unusually explicit precision/recall and observation-duration pairs. Its strongest numerical evaluation has payload-derived ground truth, but only for HTTP forwarding at one proxy, with selective traffic removal creating nontrivial negative examples.

The broad enterprise pictures elsewhere in the report are qualitative because their full ground truth is unknown. The five-minute and one-hour results therefore should not be treated as a rapid complete-map benchmark for heterogeneous systems. Caching, load balancing and multiplexing complicate detection; the separate DNS example shows why longer observation can expose more relationships even where the map already looks plausible.

## Key numbers

- At a 5% target FDR, precision/recall were 97.6%/88.1% after five minutes and 97.1%/91.3% after one hour (^f2).
- 95 clients and nine upstream proxies in the constructed labeled test (^f1).

## Methods and limits

Positive labels derive from observed payload-matched forwarding. Never-active alternate services, dormant failover and scheduled jobs have no measured recall. CT-NOR uses statistical dependence, which does not itself prove counterfactual failure dependence. A confidence threshold is not proof of coverage, and the report's statistical guarantees depend on the fitted model/test assumptions.

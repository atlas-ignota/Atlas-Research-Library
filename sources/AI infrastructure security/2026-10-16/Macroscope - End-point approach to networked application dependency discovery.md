---
type: "source"
kind: "paper"
title: "Macroscope: End-Point Approach to Networked Application Dependency Discovery"
author: ["Popa, Lucian", "Chun, Byung-Gon", "Stoica, Ion", "Chandrashekar, Jaideep", "Taft, Nina"]
issued: "2009-12"
publisher: "Proceedings of the 5th international conference on Emerging networking experiments and technologies"
link: "https://doi.org/10.1145/1658939.1658966"
doi: "10.1145/1658939.1658966"
bib: "verified"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Macroscope: End-Point Approach to Networked Application Dependency Discovery

**Provenance.** Original CoNEXT 2009 paper, followed from NSDMiner's references. Read the [conference-hosted PDF](https://conferences.sigcomm.org/co-next/2009/papers/Popa.pdf), especially §§2–4; Table 2 visually checked on printed p.235 / physical p.7. The helper returns the shortened title Macroscope, but DOI, authors and venue identify this work; its full printed title is retained.

**Who is behind it.** UC Berkeley and Intel Labs Berkeley networking researchers. This is an evaluation of their own host-assisted method in one enterprise's standard Windows laptop environment. Its target is frequently relevant static application-to-service relations, which differs from mapping every destination a running system could use.

## Facts

- Data came from "52 employee laptops" over "11 weeks" (§4, p.233); the introduction instead says 53 end-hosts. Only traces captured inside the corporate network were analyzed. The endpoint tracer samples process/connection associations and joins them to packet data (§3). Original study, published 2009; exact collection dates not given. ^f1
- Table 2, "Accuracy of Static Dependency Detection" (p.235), contains 61 ground-truth edges across 12 applications. Summing its Macroscope cells gives TP=58, FP=11, FN=3: reader-derived precision 84.1% and recall 95.1%. Original experiment; counts visually checked. Ten false positives belong to Outlook; the remaining one belongs to conf. ^f2
- The reference labels depend on known managed servers, later connection attempts and administrator judgments, ultimately a "best guess" (§4.2, p.235), rather than a source-code/configuration census. Short unsampled connections and delegated DNS lookups can be absent from the reference set. Original methodological disclosure. ^f3
- The three missed static relations were caused by "infrequent usage" (§4.2, p.236). External destinations are collapsed behind an enterprise proxy, and most applications' DNS requests cannot be attributed correctly because the OS delegates them (§4.2). Original limitations. ^f4

## Views

- Popa and coauthors argue that endpoint process context improves application association and reduces manual seed selection compared with traffic-only correlation. They report Orion's best-recall seed choice finding roughly 91% of static dependencies but many false candidates; optimizing false positives reduces recall to roughly 57% (§4.2, p.236). These are author reimplementation results, not the original Orion experiment. ^v1

## Summary

Macroscope adds process identity to observed network connections and uses prevalence across instances/users to distinguish static service dependencies from transient connections. The static category deliberately emphasizes persistent, managed services; it is not synonymous with every live dependency or every external endpoint. Twelve applications supply the labeled evaluation subset, while exploratory profiling covers more than 150 applications.

The result is a useful demonstration of the information gained from host telemetry. Its recall denominator is itself conditional on sampled flows and manual classification, however. Very short connections can escape process attribution; rare static relations may be misclassified as transient. The eleven-week dataset does not give a time-to-95%-recall result. Figure 4 varies the number of user traces, not a fixed wall-clock observation duration.

## Key numbers

- TP/FP/FN = 58/11/3, giving precision 84.1%, recall 95.1% across the Table 2 subset (^f2).
- Eleven-week collection on 52 laptops; no measured convergence time to complete dependency discovery (^f1).

## Methods and limits

Reference labels can omit unknown relations. Outside endpoints, delegated requests, rare paths, non-Windows hosts and adversarially unreliable telemetry were not comprehensively evaluated. First-page reproduction notice says "to post on servers" "requires prior speciﬁc permission"; no library full text made.

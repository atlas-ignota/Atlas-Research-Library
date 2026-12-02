---
type: "source"
kind: "paper"
title: "Coding Conflict: Bias and Visibility in Cyber-Incident Data Construction"
author: ["Kostyuk, Nadiya","Lee, Kangkyu","Lindsay, Jon"]
issued: "2026-09-11"
publisher: "International Studies Quarterly"
link: "http://dx.doi.org/10.1093/isq/sqag080"
doi: "10.1093/isq/sqag080"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
bib: "verified"
accessed: "2026-10-14"
retracted: false
areas: ["Cyber and infrastructure resilience"]
topics: ["Measuring cyber deterrence and national capacity"]
found-by: "codex-1"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# Coding Conflict: Bias and Visibility in Cyber-Incident Data Construction

**Provenance.** Primary methods paper found while auditing DCID coverage. Read the complete accessible publisher HTML, including methods, results, tables, footnotes and conclusion. Full text: Coding Conflict - Bias and Visibility in Cyber-Incident Data Construction - Full text. The author lists the accepted work under the earlier title “The Politics of Cyber Conflict Data: Explaining Inclusion and Alignment in Cyber Incident Datasets”; this is one work. bib returned 2026-09-11 and an HTML-contaminated title; the title is normalized from the publisher display, which instead labels publication 10 October 2026.

**Who is behind it.** Kostyuk is a Carnegie Mellon assistant professor; Lee is a Georgia Tech doctoral candidate and Institute for Security and Technology deputy director; Lindsay is a Georgia Tech associate professor (Author Biography). They study cyber strategy and data construction; interviews with dataset creators supplement their analysis. No funding statement appears in the article read. Their stance is that coding choices shape inference rather than that a perfect dataset is achievable.

## Facts

- Table 1 compares 429 DCID v2.0 incidents with 1,330 EuRepoC v1.0 incidents for 2000–2020: "DCID (v2.0)" and "EuRepoC (v1.0)" (Different Data-Generating Processes). As published in 2026; original cross-dataset study using the projects' records. ^f1
- Matching produces "107 matched pairs" among 1,689 merged records (Matching Shared Cyber Incidents). As published in 2026; original matching result. The thirty-day start-date prefilter makes this a lower bound on overlap, not a detection rate for true operations. ^f2
- Table 4 model 4 associates CRINK attribution with cross-recording: β = 1.585, SE .285, p < .001; severity β = 1.459, SE .225, p < .001 (Findings). As published in 2026; original logistic regression. Its “severe” classification is dataset-relative realized severity, not attempted strategic seriousness. ^f3

## Views

- Kostyuk, Lee and Lindsay describe incident data as "thrice removed from reality" (Different Data-Generating Processes): detection selects what becomes known; disclosure selects public reports; coding selects database entries. This is their methodological assessment, supported by comparison and creator interviews, not an estimated missing-operation total. ^v1
- They recommend revisiting findings across multiple datasets and adding underrepresented actors (Conclusion). Attribution to China, Russia, Iran and North Korea is a stronger driver of shared representation than target identity in their models. They do not estimate a resilience effect. ^v2

## Summary

The paper compares two incident collections that appear to study the same phenomenon but apply different eligibility, attribution and aggregation rules. DCID emphasizes attributed state operations in rival dyads; EuRepoC includes a broader set of politically relevant operations and does not always require state attribution. A textual/date prefilter followed by manual comparison identifies a limited intersection. Recorded perpetrators and targets agree more often than names or descriptive narratives.

A central finding is asymmetric selection. Operations already recorded by EuRepoC are more likely to appear in DCID if they are severe or attributed to major adversaries of Western states. The reverse relationship is weaker. This does not measure which attacks really occurred; it shows that dataset choice changes the subset researchers analyze, even after conditioning on publicly reported incidents.

This explains why combining databases is useful but does not create a ground-truth attempt denominator. Better national detection and greater public disclosure can produce higher recorded counts without more adversary attempts. Conversely, effective defense can keep an attempted operation out of a realized-harm collection. The paper also warns against treating database-defined severity as a neutral threshold for serious targeting.

The article is an important new methods anchor, not direct evidence for or against deterrence by resilience. It supports explicitly modeling the observation process and replicating findings across datasets, while being candid that covert activity remains unobservable.

## Key numbers

- Table 1: DCID 429; EuRepoC 1,330; period 2000–2020.
- Matching: 107 pairs; 1,689 merged records; candidate dates within 30 days; cosine similarity threshold .08.
- Table 4 model 4: CRINK log-odds coefficient 1.585; severity 1.459; Western target −.562, SE .225, p = .013. Exponentiation gives odds ratios, not probability ratios.
- Table 2 among matches: target agreement 91.59%; initiator 85.98%; names 70.09%; descriptions 69.16%.

## Methods and limits

- Comparison is conditional on inclusion in at least one public collection. It cannot quantify unreported activity or attack attempts.
- Matching/granularity choices can lower measured overlap; an incident can match several records.
- Footnote 6 refers to 430 expanded DCID and 1,366 expanded EuRepoC records, but also says 439 source DCID incidents, conflicting with Table 1's 429. Retain this inconsistency rather than silently reconcile it.
- Different median thresholds define severity. In several specifications, the article calls coefficients log-odds ratios; interpretation must distinguish coefficient, odds ratio and probability.
- Rivalry restriction is a scope condition, not a statistical fix for adversary motivation.

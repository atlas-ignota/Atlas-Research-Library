---
type: "source"
kind: "paper"
title: "Quantifying firm-level economic systemic risk from nation-wide supply networks"
author: ["Diem, Christian","Borsos, András","Reisch, Tobias","Kertész, János","Thurner, Stefan"]
issued: "2022-05-11"
journal: "Scientific Reports"
volume: 12
article-number: 7719
doi: "10.1038/s41598-022-11522-z"
link: "https://doi.org/10.1038/s41598-022-11522-z"
original: "https://www.nature.com/articles/s41598-022-11522-z"
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
publisher: "Scientific Reports"
edition-url: "https://www.nature.com/articles/s41598-022-11522-z"
license: "https://creativecommons.org/licenses/by/4.0"
---

# Quantifying firm-level economic systemic risk from nation-wide supply networks

**Provenance.** Imported from Escher’s dot draft (Supply Networks 2022 - Conditional Losses and Substitution Assumptions.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9092945/fullTextXML); remaining draft material was retained under the two-fact import rule, without independent replication. Supplement S7 was inaccessible; its trade-volume coverage and ownership-consolidation claims are omitted.

## Who is behind it

Network researchers and a Hungarian central-bank collaborator; public funding, no declared conflicts.

## Facts

- The reconstructed 2017 network contains 91,595 firms: "91,595 companies" (Results, network reconstruction). As of 2026-10-15; original source account/analysis. ^f1
- Separate single-firm shutdown simulations yield a plateau of approximately 23% of network output for 32 firms under generalized-Leontief assumptions, versus approximately 42% for 66 when all inputs are essential: "32 companies" (Results, Distribution of economic systemic risk; Figure 3). These are conditional modeled losses, not observed GDP losses or failure probabilities. As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors propose backup suppliers and inventory buffers (Discussion). The dependency map motivates investigation, but neither proposal receives a demonstrated cost-effectiveness estimate. ^v1

## Summary

The authors reconstruct a Hungarian firm-level supply network from VAT data and simulate individual-firm shutdowns under alternative production and supplier-replacement assumptions. Concentrated modeled losses depend on input essentiality and market-share proxies, identifying conditional vulnerabilities without measuring realized losses or recovery time.

## Key numbers

91,595 firms; generalized-Leontief plateau approximately 23% for 32 firms, versus 42% for 66 under all-essential inputs (Results, Figure 3; f1–f2).

## Methods and limits

Production functions follow industry categories; supplier replacement uses market-share proxies, not verified spare capacity. Missing transactions require accounting reweighting. International links, dynamic restructuring and interacting upstream/downstream shocks are excluded. Iterations are not elapsed time; no recovery-duration inference. Model sensitivity is not a confidence interval.

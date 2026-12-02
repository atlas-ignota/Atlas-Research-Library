---
type: "source"
kind: "paper"
title: "Randomized Controlled Trials for Phishing Triage Agent"
author: ["Bono, James"]
issued: 2025-11-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.13860"
arxiv: "2511.13860"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Randomized Controlled Trials for Phishing Triage Agent

**Provenance.** Vendor-run randomized study found by analyst-triage searches. Read [v1 primary HTML](https://arxiv.org/html/2511.13860v1), methods/results and native table labels. The arXiv bib helper failed with HTTP 503; metadata is from the manuscript/page, bibliography pending. Timing inconsistency below appears in the source rather than only PDF extraction.

**Who is behind it.** Microsoft author evaluating Microsoft Security Copilot's phishing product, using external analysts. Commercial interest and selected email corpus matter; headline productivity includes counterfactual filtering rather than only observed full-queue work.

## Facts

- The paper reports 167 assigned subjects in Control/Aware/Blind groups of 52/56/59. Each queue has 25 emails, five malicious: "20% malicious samples" (§2). One synthetic false negative and one synthetic false positive are inserted. Footnote1 says thirteen sub-40%-accuracy responses were excluded; whether 167 is pre/post exclusion is not fully reconciled here. Original November 2025 report. ^f1
- Control raw recall is .79, implying 21% misses across malicious items (Table2). For malicious items wrongly labeled benign by the agent, miss rates are 46% Aware versus 17% Control, p=.001 (Table4): "Agent SFN (Missed)". This is a specific misleading-aid subset, not total harmful-agent-action recall. Original November 2025 experiment. ^f2
- Table3's "Aware Time per Email (s)" gives 2.8 malicious, 1.8 benign and 50.5 full-corpus seconds; Control gives 1.9, 2.4 and 56.9. These cannot be consistent per-email arithmetic means. No reliable per-alert latency is inferred from this table. Original November 2025 source discrepancy. ^f3
- Operational corpus prevalence is 11/93=11.82%, but the experimental queue uses 20%; applying rates at 11.82% is counterfactual (§2/Appendix B): "counterfactual". Agent-positive items are placed first in treatment queues. Original November 2025 design. ^f4

## Views

- Bono argues filtering benign-classified email and prioritizing likely attacks produces large productivity gains. The paper assumes changing malicious prevalence does not substantially change control expectations (footnote2); this is not a tested prevalence-invariance result. ^v1

## Summary

The randomized aid comparison offers evidence of automation bias: analysts miss more malicious items when an AI wrongly calls them benign. Queue ordering, displays and benign-filtering counterfactuals explain why this cannot be read as simply a faster human with unchanged detection. The original agent happened to classify the small corpus perfectly; errors were introduced to study reliance. Headline productivity and the inconsistent time table are unsuitable as an unqualified service-latency estimate.

## Key numbers

- Experimental malicious prevalence 20%; manual recall .79 (Tables2/4).
- Misleading benign aid: 46% versus 17% misses (Table4).
- Time-per-email table internally inconsistent; no repaired units supplied.

## Methods and limits

Twenty-five-item queues, synthetic advice errors, vendor evaluation, selected emails and accuracy-based exclusions. The .79 recall is the raw control mean; treatment regression adjustments are separate quantities. No ultra-rare queue, adaptive agent deception or measured total investigation-latency distribution.

---
type: source
kind: paper
title: "Out-of-Distribution Generalization of Risk Aversion in Language Models"
author: ["Zhang, Kristina", "Okoroafor, Junior Chinomso", "Maltbie, Benjamin", "Lin, Andrew", "Bokka, Abhitej", "Thornley, Elliott"]
issued: 2026-07-02
revised: 2026-09-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.02755"
original: "https://arxiv.org/html/2607.02755v2"
doi: "10.48550/arXiv.2607.02755"
arxiv: "2607.02755"
edition: "v2; v1 consulted for version comparison"
license: "CC BY-NC-ND 4.0"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["AI control protocols and their limits"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2607.02755v2"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/RiskAverseOOD - Lottery Generalization Is Not Takeover Deterrence.md"
---

# Lottery generalization is not takeover deterrence

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Read v2 HTML and appendices; compared v1 tables. No code/data execution or replication.

## Who is behind it

Zhang and colleagues test their benchmark; Thornley coauthored the motivating proposal. Relevant original experiments, not independent assurance. Funding not established.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Original v2 results (2026-09-20): Qwen3-8B SFT reaches 70.2%±3.3pp astronomical-stakes cooperation, versus baseline 2.5%; denominator is "over parsed responses" (Table 1; Appendix B). Variation is one standard deviation across five seeds. ^f1

- Steering reaches 77.8%±1.8pp cooperation but MMLU-Redux falls from 73.9% to "47.7%" (Tables 1–2; Appendix D; original v2, 2026-09-20). Its score includes answer-format failures. ^f2

## Methods and limits

Training uses 1,000 synthetic low-stakes situations, payoffs ±$100; astronomical evaluation uses 1,000 prompts up to $10^100. Tests share format; models span 1.7–14B parameters. Cooperation/rebellion are gamble labels, not observed actions against humans. Reward-model 99.6% is pair ranking, not choice generation. Real-resource incentives, broad alignment and long-horizon capability retention remain unestablished. V1's steering result differs; use v2 consistently.

## Views

Authors judge partial transfer promising but insufficient for a reliable failsafe. ^v1

## Summary

Original v2 results (2026-09-20): Qwen3-8B SFT reaches 70.2%±3.3pp astronomical-stakes cooperation, versus baseline 2.5%; denominator is over parsed responses (Table 1; Appendix B). Variation is one standard deviation across five seeds. Steering reaches 77.8%±1.8pp cooperation but MMLU-Redux falls from 73.9% to 47.7% (Tables 1–2; Appendix D; original v2, 2026-09-20). Its score includes answer-format failures. Training uses 1,000 synthetic low-stakes situations, payoffs ±$100; astronomical evaluation uses 1,000 prompts up to $10^100. Tests share format; models span 1.7–14B parameters. Cooperation/rebellion are gamble labels, not observed actions against humans. Reward-model 99.6% is pair ranking, not choice generation. Real-resource incentives, broad alignment and long-horizon capability retention remain unestablished. V1's steering result differs; use v2 consistently.

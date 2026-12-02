---
type: source
kind: post
title: "The path to ubiquitous AI"
author: ["Bajic, Ljubisa"]
publisher: "Taalas"
link: "https://taalas.com/the-path-to-ubiquitous-ai/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The path to ubiquitous AI

**Provenance.** Read Taalas' primary product essay, especially Early Products, following the pause paper's commercial hardwired-chip lead. No publication date is displayed in the read article body; search-engine dates were not used as issued dates.

**Who is behind it.** Ljubisa Bajic writing for chip vendor Taalas about its own platform. Vendor benchmarks and commercial claims; no independent physical audit or training evaluation is supplied here.

## Facts

- Taalas describes HC1 as "hard-wired with Llama 3.1 8B" (Figure 1 caption). As accessed October 15, 2026; original vendor product description, not an independently verified silicon claim. ^f1
- The same article advertises "support for fine-tuning via low-rank adapters (LoRAs)" (Early Products). Same access date; original vendor claim. It does not establish that adapter optimization runs on HC1. ^f2
- The performance figure specifies "Input sequence length 1k/1k" and identifies Taalas labs as its own measurement source (Figure 2 caption). Same access date; vendor benchmark conditions. ^f3

## Views

- Bajic argues model-specific silicon can improve inference economics through specialization and combined storage/computation. The article is a commercial case for the architecture, with no quantified adversarial-security confidence. ^v1

## Summary

Commercial model-specific silicon and a certified inference-only chip are different claims. Taalas intentionally retains an adaptation facility alongside its largely hardwired base. That is useful evidence about the product's advertised flexibility, rather than a demonstrated security bypass.

## Key numbers

- Claimed 17,000 tokens/s/user for Llama 3.1 8B under the stated 1k/1k benchmark (Early Products/Figure 2; ^f3).

## Methods and limits

Product essay, not published RTL, netlist analysis, independent throughput replication or training study. The read page does not specify adapter-training location, adapter loading/authentication policy, debug exposure or a residual training factor.

**Library inference.** A treaty inference-only whitelist would need to specify whether mutable adapters are accepted and how they are constrained. A hardwired base model alone does not settle that question; LoRA support alone does not show high-throughput arbitrary pretraining.

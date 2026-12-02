---
type: "source"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Characterizing the Implementation of Censorship Policies in Chinese LLM Services"
author: ["Ablove, Anna","Chandrashekaran, Shreyas","Qiang, Xiao","Ensafi, Roya"]
issued: 2026
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2026.231761"
doi: "10.14722/ndss.2026.231761"
tier: 2
---

# Characterizing the Implementation of Censorship Policies in Chinese LLM Services

**Provenance.** Primary NDSS paper; bib verified. Read methods, blocking results, discussion and ethics in the official PDF: https://www.ndss-symposium.org/wp-content/uploads/2026-s1761-paper.pdf. Public PDF retained in downloads; no reproduction license established for a full-copy library edition.

**Who is behind it.** University of Michigan censorship/security researchers and Berkeley's Xiao Qiang. Their expertise is service implementation and information controls. This paper deliberately leaves weight-level alignment outside its central analysis.

## Facts

- March 9–16, 2025 measurements used 80 sensitive questions in three languages, five repeats and five services: “five separate tests” (§III). Original experiment. Services include DeepSeek-V3, Qwen2.5-Max and Kimi-1.0. ^f1
- Traffic inspection finds input, output and post-search blocking; “All services send partial or full responses to the client” when output blocking occurs (§VI-C). Original, same period; visible UI refusal can conceal text already transmitted. ^f2

## Views

- Ablove and colleagues argue that auditing content accessibility requires the deployed service, including its filtering pipeline, rather than model alignment alone (§VIII). ^v1

## Summary

The researchers intercepted their own client traffic and compared server events with displayed output. This locates restrictions outside the model and shows that search results or generated text can reach the client while disappearing from the interface. It complements local-weight tests, which isolate a different layer.

## Key numbers

- 80 questions × three languages × five repeats per service; five services (§III; f1).

## Methods and limits

Expert-selected sensitive prompts and a one-week historical snapshot. Search was enabled. Service filtering is established; the proportion attributable to learned political dispositions is not. No fine-tuning or downstream agent-action test.

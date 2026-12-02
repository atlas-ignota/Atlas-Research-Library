---
type: "source"
kind: "paper"
title: "Uncensored Open-weight Models: Redistribution as the Persistence Layer"
author: ["10a Labs","Garcia, Juliette","May, Hailey","McKenzie, Bobby","Pham, David","Swain, Matthew","Valdez, Joshua","Wieland, Corie","Yahn, Zachary"]
issued: "2026-09-04"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.05241"
arxiv: "2609.05241"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Open-weight release governance and staged access"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Uncensored Open-weight Models: Redistribution as the Persistence Layer

**Provenance.** September 2026 preprint found by tracing an aggregator's takedown-survival headline to the primary report; read v1 PDF, especially §§2.1, 3.1, 4.1–4.2. [Versioned HTML](https://arxiv.org/html/2609.05241v1). The bib helper verified title/date but emitted a spurious colon author; the document's author list supplies the corrected frontmatter. Uncensored Open-weight Models - Redistribution as the Persistence Layer - Full text

**Who is behind it.** Eight authors affiliated with 10a Labs; the report asks to be cited corporately. Primary ecosystem research from an AI-safety-oriented organization. The read report gives no funding disclosure. Its enforcement interpretation should be distinguished from the descriptive repository counts.

## Facts

- Keyword searches and producer crawls yielded 17,727 candidates; classifications yielded 3,471 original models and 8,164 compressed redistributions. Counts refer to "repositories rather than unique sets of model weights" (§2.1, PDF p.2). January 2024–early March 2026 publication window; original data analysis. ^f1
- Triangle104's account and models were removed after collection; the authors say its 936 redistributions "continue to persist as downstream copies across the ecosystem" (§4.1, p.7; Table 1 p.3). Author assertion without a dated surviving-file inventory or named removal requester/grounds. ^f2
- Classification used one GPT-5 pass "without human ground-truth validation" (§4.2, p.8); precision and recall were unmeasured. Original methodological disclosure, September 2026. ^f3

## Views

- 10a Labs argues producer removals do not meaningfully reduce availability and that concentrated redistributors are a stronger intervention point (§4.1). The cross-sectional multiplier motivates this view; no before/after takedown experiment estimates the size of that effect. No quantified confidence is supplied. ^v1

## Summary

The report maps production, repackaging and application references to uncensored open-weight models. Its useful addition is separating original safety modification from quantization and redistribution: the actors who produce modified weights often differ from the actors who make them convenient to download and deploy. Three redistributors account for 52% of compressed redistributions; the average original has about 2.4 repacks. GitHub application metadata frequently references Ollama, showing the importance of deployment-oriented distribution layers.

The title and abstract make a stronger persistence claim than the research design directly measures. Temporal analyses use repository publication dates, not a repeated availability panel. Triangle104 is the concrete removal example, but the paper does not say when removal occurred, who requested it, why, which successor files were checked, or how long they remained retrievable. Those omissions prevent calculating response latency or post-removal survival. Treat this as a map of potential redundancy and a lead for a longitudinal study.

## Key numbers

- 3,471 originals; 8,164 compressed redistributions; about 2.4 repacks per original (§2.1, p.2).
- Three redistributors supply 52%; Triangle104 contributes 936 (§3.1/Table 1 pp.2–3).
- 1,643 GitHub applications; 43% mention Ollama (§3.3). A README reference is not independently observed deployment.

## Methods and limits

- Keyword/crawl sampling, metadata classification and public GitHub search; coverage excludes private hosts and several other model registries (§4.2).
- No binary deduplication, removal-event timing series, controlled takedown trial or measured torrent survival. A repository multiplication ratio is not a takedown failure rate.

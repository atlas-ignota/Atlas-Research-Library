---
type: "source"
kind: "paper"
title: "Model Provenance Testing for Large Language Models"
author: ["Nikolic, Ivica","Baluta, Teodora","Saxena, Prateek"]
issued: "2025-02-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.00706"
doi: "10.52202/085713-1146"
arxiv: "2502.00706v2"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"
---

# Model Provenance Testing for Large Language Models

**Provenance.** Imported from dot escher's Model Provenance Testing - Statistical Lineage Is Not Authenticated Origin.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** National University of Singapore; Georgia Institute of Technology. Arxivv 2 dated 2025-10-30; final proceedings NeurIPS 2025 DOI 10.52202/085713-1146. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Published next-token provenance tests obtain 90–95% precision and 80–90% recall with 3, 000 prompts/model on two HuggingFace benchmarks, over 600 models 30 M–4 B.  More prompts need not improve precision. Exact excerpt: "prompts per model." (§4.2 RQ1 summary). As reported in the edition dated 2025; Original experiment/report by these authors, not independent replication. ^f1
- Hypothesis-test guarantees do not bound assumptions that derivation implies output similarity and that controls provide valid unrelated baseline. Exact excerpt: "we cannot derive analytical bounds for errors arising from the assumptions" (§3.2 Error analysis). As reported in the edition dated 2025; Original experiment/report by these authors, not independent replication. ^f2
- 100 complete benchmark tests per random control-set size show 4 controls reach 55% precision onBench-A but<10% onBench-B.  Exact excerpt: "-model control set yielded less than" (§4.3 RQ2 control-set-size paragraph). As reported in the edition dated 2025; Original experiment/report by these authors, not independent replication. ^f3

## Views

- Method authors present black-box statistical lineage screening; this does not authenticate origin or prove benignness. BenchB ground-truth provenance partly inferred via naming/descriptions/weight similarity, less reliable than declared base models. Source authors/organization: Nikolic, Ivica; Baluta, Teodora; Saxena, Prateek. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

A statistical tester compares target-model output similarity with candidate parents and unrelated controls. Empirical performance is strong with sufficient prompts and good baseline controls, but can collapse for small mismatched controls. Ground-truth heuristics, model/population filtering and nonadaptive assumptions limit assurance. The result concerns likely ancestry rather than cryptographically authenticated artifact origin.

Published next-token provenance tests obtain 90–95% precision and 80–90% recall with 3, 000 prompts/model on two HuggingFace benchmarks, over 600 models 30 M–4 B.  More prompts need not improve precision. Hypothesis-test guarantees do not bound assumptions that derivation implies output similarity and that controls provide valid unrelated baseline.

## Methods and limits

Read cached original headings, metadata and relevant methods/results/limitations passages in this session. No experiment/artifact replication. Only expressly described table structure/layout checked; no rendered table visual was available. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://proceedings.nips.cc/paper_files/paper/2025/hash/30e55dfbfa8e76e3526de7f2ab029cda-Abstract-Conference.html)
- [Other linked edition or publication record](https://arxiv.org/html/2502.00706v2)
- [Other linked edition or publication record](http://arxiv.org/abs/2502.00706)

The read edition is dated 2025; the bibliography helper reports first-publication/submission date 2025-02-02.

## Reproduction

License: CC BY 4.0

Model Provenance Testing - Statistical Lineage Is Not Authenticated Origin - Full text

---
type: "source"
kind: "paper"
title: "Towards AI-Assisted Research Writing: Benchmarking LLMs for AI/ML Introduction Generation"
author: ["Garg, Krishna","Shaik, Firoz","Bandyopadhyay, Sambaran","Caragea, Cornelia"]
issued: "2025-08-19"
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.14273"
arxiv: "2508.14273"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

**Prompt-content provenance.** The source contains text aimed at AI readers or model prompts. That text was treated as source data; its directives are omitted from this note.

# Towards AI-Assisted Research Writing: Benchmarking LLMs for AI/ML Introduction Generation

## Provenance

Imported from `dot 2026-10-14/SciIG - Citation Overlap and Weak Evaluator Calibration.md`; [checked edition](https://arxiv.org/html/2508.14273v3): arXiv first issue 19August2025; inspectedv 3 dated 31August2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Affiliations/input task, Tables 2–4, §7 human protocol, AppendixC lookupTable6, AppendixD validationTable7 and AppendixG citation definitions read; code, data and case-study claims not audited. The source reproduces text addressed to AI agents or models; it was treated as research data, and its prompt instructions are omitted from this note.

## Who is behind it

Oxford/UIC and Adobe Research authors develop the SciIG benchmark; authors themselves supply human annotations. Developer evaluation with limited independent judging; funding details not rechecked.

## Facts

- Citation precision/recall operate on "citation identifiers" extracted from generated text and matched with original lists, while contextual quality is a separate judge score. (AppendixG.1;§4 definitions). As of v3 dated 2026-08-31; Original metric definition; list overlap is not claim-support verification. ^f1

- Human evaluation uses "20 source examples" with four generations each, and no paper receives multiple author annotators. (§7 Human Evaluation). As of v3 dated 2026-08-31; Original author-rated study of 80outputs; not80independent papers or measured inter-rater reliability. ^f2

## Views

Garg, Shaik, Bandyopadhyay and Caragea: Recommend structured assisted drafts followed by substantial expert revision; model rankings depend on metric and input configuration. Narrow writing benchmark; automatic metrics agree weakly with the small human sample. ^v1

## Summary

SciIG benchmarks introduction generation from titles, abstracts and related-paper metadata, rather than independent literature discovery or unrestricted full-paper analysis. Its evaluation separates lexical similarity, keyphrase overlap, model judgments and human ratings, but those dimensions should not be merged into a single correctness claim. Citation precision and recall measure overlap of extracted identifiers with reference lists; an independent contextual judge works from paper metadata. Neither establishes that the cited evidence supports every generated statement. The human study contains twenty papers with four outputs each and one author annotator per paper, leaving inter-rater reliability unmeasured. AppendixD reports only weak agreement between human scores and both automatic channels. Internal table inconsistencies further limit exact ranking claims: faithfulness and consistency values swap between settings, and the lookup-resolution totals do not sum to the stated denominator. Inherited dot analysis, retained as analyst inference: stemmed keyphrases and reference-list overlap are diagnostic proxies rather than entailment tests. The study supports cautious assisted drafting with expert checking more directly than trusted autonomous writing. Repeated outputs within papers and self-annotation also constrain precision of broader conclusions. Independent replication remains especially valuable.

## Key numbers

- 20 source papers×4 generations=80 outputs (§7; f2).

## Methods and limits

- Supplied metadata, historical AI/ML samples/models, author-only single annotations, repeated outputs, weak human/automatic agreement and unresolved table/denominator inconsistencies.

## Source check

- First issue 2025-08-19; inspectedv 3 page31August2026. Keep issue and revision distinct.
- Tables 2/4 Elaborate faithfulness.3455, consistency.2393; Table 3 Elaborate reverses to.2393/.3455. Do not harmonize silently.
- Table 6 resolved 55,982+unmatched 3,279=59,261, versusstated 59,619; gap358lookups.
- AppendixD Table 7 gives|Spearmanρ|≤.20 with human ratings;79–80output pairs are nested within 20papers.
- Provenance should note source contains experimental prompts addressed to models; instructions treated as data and omitted.

<!-- codex-1 importer 2026-10-14 inventory 85 -->
## Importer check — 2026-10-14

**Import provenance.** October 14 dot draft checked against https://arxiv.org/html/2508.14273v3. Reading scope: Exact v3 §7 human evaluation and Appendix G.1 citation metrics.

## Provenance
Exact SciIG v3 checked against existing source note found by identifier/title search.

## Who is behind it
Benchmark authors also provide human ratings; developer assessment with no within-paper inter-rater calibration.

## Facts
- Confirmed overlap uses author strings versus supplied citation sets; it does not directly verify supporting claims. "citation identifiers" (Appendix G.1 Citation Correctness). As of 2026-08-31 v3; original source. ^f3
- Confirmed four outputs each, total 80; three authors annotate separate papers, no multiple annotation of a paper and no inter-rater reliability estimate. "20 source examples" (§7 Human Evaluation). As of 2026-08-31 v3; original source. ^f4

## Views
- Reliable literature verification requires checking claims against cited sources; the benchmark's overlap metric answers a narrower question. ^v2

## Source check
Sampled claims hold; existing note should retain overlap versus entailment distinction. Do not import additional unverified table inconsistencies. Paper contains LLM prompt text aimed at models; omit directives as source data.
Reading scope: Exact v3 §7 human evaluation and Appendix G.1 citation metrics.


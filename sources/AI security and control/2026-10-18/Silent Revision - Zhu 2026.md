---
type: source
kind: paper
title: "Silent Revision: Measuring Undisclosed Change in the Safety Frameworks of Frontier AI Developers"
author: ["Zhu, Louis Yiven"]
issued: 2026-09-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.08789"
arxiv: "2609.08789"
accessed: 2026-10-18
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Frontier developer safety-policy revisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Silent Revision: Measuring Undisclosed Change in the Safety Frameworks of Frontier AI Developers

**Provenance.** Read arXiv v1's main text, codebook, examples and limitations; checked the public corpus README/manifest. Found through a search for longitudinal framework analyses. Bibliographic helper matched this work. Silent Revision - Zhu 2026 - Full text.

**Who is behind it.** Louis Yiven Zhu, University of Oxford. Single-author preprint under workshop review. LLMs produced first-pass coding; the author adjudicated a subset. No independent agreement result is reported; no funding declaration was identified in the read acknowledgements.

## Facts

- Eight pairs with developer accounts contain "257 of 383" material changes silent under strict coding: 67%, 95% CI 62–72; lenient coding gives 53% (§5, p.6). Original content-analysis results, September2026. Four xAI pairs without accounts have no defined silence rate. ^f1
- Of 299 traced material changes, "229 weaken, remove or relocate" commitments: 77%; 174 additions are reported separately (§5, p.7). Original coded result; the denominator excludes additions, so this is not 77% of every textual edit. ^f2
- Reliability caveat: "Inter-coder agreement is not yet reported" (§7, p.8). Original method disclosure, same date. ^f3

## Views

- Zhu recommends enumerating material amendments and their direction, reasoning that justifications explain motives but may omit the changes themselves (§6). He does not infer developer intent from silence. ^v1

## Summary

The study aligns old/new commitments and compares them with developer change accounts. It covers twelve traced pairs from a corpus of twelve developers; narrative versus itemized-account differences are only suggestive under a nesting-aware test. Strict coding treats partial disclosure as silent. Mixed tightening/weakening is coded weakened by rule, so headline direction depends on the codebook. Redlines receive zero silence by construction. The corpus is a valuable historical source, while the coding needs independent replication.

## Key numbers

710 commitment rows; 244 individually adjudicated; 383 accounted-for-pair material changes; 299 traced material changes excluding additions (§§3–5).

## Methods and limits

LLM first pass with unfixed sampling; author adjudication, incomplete second coding, eight account-bearing pairs and nested changes. Statistics were not recomputed in this run. Provider documents retain their own rights: the corpus's CC BY data licence does not license the labs' PDFs.

## Other versions and resources

[Corpus and code](https://github.com/louisyzhu/frontier-safety-framework-corpus); [versioned dataset](https://doi.org/10.5281/zenodo.22670700). Only arXiv v1 listed on access. The manifest locates same-label replacements and missing historical texts; its archive timing is attributed where not independently rechecked.

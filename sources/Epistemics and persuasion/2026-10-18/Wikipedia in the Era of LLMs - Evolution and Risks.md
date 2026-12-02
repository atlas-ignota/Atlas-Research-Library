---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Wikipedia in the Era of LLMs: Evolution and Risks"
author: ["Huang, Siming","Xu, Yuliang","Geng, Mingmeng","Wan, Yao","Chen, Dongping"]
issued: "2025-03-04"
publisher: "arXiv"
link: "https://arxiv.org/abs/2503.02879"
arxiv: "2503.02879"
license: "CC BY 4.0"
tier: 1
bib: "verified"
edition-read: "arXiv v2, March 2, 2026; TMLR February 2026"
related-publication: "Transactions on Machine Learning Research, February 2026"
---

# Wikipedia in the Era of LLMs: Evolution and Risks

**Provenance.** Full v2 paper read through the arXiv PDF; its header states TMLR publication in February 2026. [Journal review record](https://openreview.net/forum?id=ahVmnYkVLt) fetch was blocked; the arXiv route worked. Bib verifies the original 2025 preprint metadata; analysis here uses the March 2026 edition.

**Who is behind it.** Authors at Huazhong University of Science and Technology, ENS-PSL/LATTICE and SISSA. Disclosed support includes France 2030 ANR-23-IACL-0008 and the ENS-PSL BeYs Chair. Researchers propose their own measurement and simulation framework; its assumptions require scrutiny.

## Facts

- The corpus uses Wikipedia versions "from 2018 to 2025" on January 1, covering eight categories, plus 6,690 Featured Articles and 2,029 corresponding Simple English articles (§3, p. 3). Original assembled dataset; category sizes range from 31,132 to 55,121. ^f1
- Word-frequency calibration uses GPT-4o-mini rewrites and historical trends. The reported impact is "approximately 1%" in some categories, with the immediate warning that "using different words for estimation will also produce different results" (§4.1, p. 5). Original model-based aggregate estimate, not confirmed AI-written article counts. ^f2
- The paper expressly describes some analyses as "primarily correlational" (Limitations, p. 13). Original methodological qualification, March 2026 edition. Its pageview trends do not definitively identify LLM causation. ^f3

## Views

- Huang and colleagues see limited current influence but reasons to monitor Wikipedia's linguistic structure and downstream NLP use. Their machine-translation and retrieval risks are explored through simulated contamination; they are not documented failures of actual deployed benchmarks or live knowledge bases. ^v1

## Summary

This work complements new-article classifier estimates with a different population and method. It assembles annual snapshots of existing pages in eight subject categories and uses word-frequency changes to estimate aggregate influence. Calibration compares historical Featured Article prose with model rewrites; a pre-LLM trend is fitted and extrapolated before post-2022 estimates are adjusted.

Its roughly 1% result is an inferred linguistic influence under this model. It does not identify which pages are machine-authored, count verified generation events, or estimate the same new-article share as Brooks and colleagues. Vocabulary choice and simulation design affect the estimate. The paper also compares style measures and describes slight scientific-category traffic declines, while acknowledging uncertainty about their relation to LLMs.

Separate experiments alter Wikipedia-derived translation and retrieval material to examine potential downstream effects. These suggest evaluation scores and model rankings can change and retrieval may perform worse under some simulated conditions. Such findings establish conditional mechanisms, rather than observed contamination across production systems. The authors' own limitations distinguish correlational patterns and simulated experiments from knowledge of human editors' actual workflows.

## Key numbers

2018-2025 snapshots; eight categories; 6,690 Featured Articles; 2,029 Simple English counterparts; approximately 1% modeled influence in certain categories (f1-f2).

## Methods and limits

Mixture-style word-frequency inference, GPT-4o-mini calibration, selected vocabulary and extrapolated baseline trend; descriptive traffic/style analyses and controlled NLP simulations. No article-level generation ground truth or causal field experiment. An assertion that detrending separates causality does not itself establish a valid counterfactual.

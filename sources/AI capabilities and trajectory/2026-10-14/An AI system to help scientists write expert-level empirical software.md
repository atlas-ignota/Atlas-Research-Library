---
type: "source"
kind: "article"
title: "An AI system to help scientists write expert-level empirical software"
author: ["Aygün, Eser","Belyaeva, Anastasiya","Comanici, Gheorghe","Coram, Marc","Cui, Hao","Garrison, Jake","Johnston, Renee","Kast, Anton","McLean, Cory Y.","Norgaard, Peter","Shamsi, Zahra","Smalling, David","Thompson, James","Venugopalan, Subhashini","Williams, Brian P.","He, Chujun","Martinson, Sarah","Plomecka, Martyna","Wei, Lai","Zhou, Yuchen","Zhu, Qian-Ze","Abraham, Matthew","Brand, Erica","Bulanova, Anna","Cardille, Jeffrey A.","Co, Chris","Ellsworth, Scott","Joseph, Grace","Kane, Malcolm","Krueger, Ryan","Kartiwa, Johan","Liebling, Dan","Lueckmann, Jan-Matthis","Raccuglia, Paul","Wang, Xuefei Julie","Chou, Katherine","Manyika, James","Matias, Yossi","Platt, John C.","Dorfman, Lizzie","Mourad, Shibl","Brenner, Michael P."]
issued: "2026-05-19"
publisher: "Nature"
link: "https://www.nature.com/articles/s41586-026-10658-6"
doi: "10.1038/s41586-026-10658-6"
license: "https://creativecommons.org/licenses/by/4.0"
accessed: 2026-10-14
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# An AI system to help scientists write expert-level empirical software

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Published Nature article: GIFT-Eval methods, COVID forecasting methods, software-search design and code availability; supplemental tables and code not rerun.

## Provenance
Google-led peer-reviewed article, imported from the ERA draft; read published methods for GIFT-Eval and retrospective COVID forecasting.

## Who is behind it
Google researchers develop and evaluate ERA. This is developer evidence; code is released, but no independent rerun was made here.

## Facts
- Per-dataset searches cover "92 of the 97" GIFT-Eval datasets; five compute-excluded datasets receive naive-baseline scores (Methods, Per-dataset solution; May 18, 2025 snapshot; original experiment). ^f1
- COVID forecasting uses data "available as of 1 May 2025" across the retrospective season, ignoring historical data-availability differences (Methods, COVID-19 dataset; original experiment). ^f2

## Views
- The authors argue that searching over executable scientific software can accelerate empirical research where a metric supplies feedback. ^v1

## Summary
ERA uses model-generated candidate code and search over revisions to optimize explicit scientific objectives. The inspected forecasting methods show that this is a structured optimization workflow with supplied datasets, evaluation functions and software environments. Candidate solutions are selected on validation folds and tested on held-out data. The per-dataset GIFT-Eval configuration runs a separate 300-node search for each of 92 datasets; the five largest datasets are assigned naive-baseline scores because of computational constraints. A unified configuration instead searches for a forecasting library spanning all 97 datasets and selects among eight preset configurations on validation data. Human input also matters: adding a holidays library and expanding configuration choices changed the resulting solution. The comparisons intentionally use the May 18, 2025 GIFT-Eval snapshot because later dataset corrections, scoring revisions and leaderboard categories would undermine direct comparison. Thus the evidence concerns performance under a fixed historical protocol, rather than current leaderboard leadership. The COVID forecasting comparison has another temporal limit: all retrospective forecasts use data available on May 1, 2025, without reproducing exactly what was available at each forecast date. It does not by itself measure autonomous scientific agenda selection, causal explanation, researcher-equivalent productivity or sustained frontier-lab automation.

## Key numbers
- 92/97 datasets searched separately, with the remaining five assigned naive-baseline scores (GIFT-Eval methods; fact 1).
- Retrospective COVID forecasts use the May 1, 2025 data snapshot (COVID-19 methods; fact 2).

## Methods and limits
Validation-guided code search with held-out tests; developer evaluation, historical protocol snapshot, computational exclusions and retrospective data availability limit interpretation. No independent rerun.

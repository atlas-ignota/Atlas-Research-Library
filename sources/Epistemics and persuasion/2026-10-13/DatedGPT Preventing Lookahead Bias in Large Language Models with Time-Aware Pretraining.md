---
type: "source"
kind: "paper"
title: "DatedGPT: Preventing Lookahead Bias in Large Language Models with Time-Aware Pretraining"
author: ["Yan, Yutong", "Tang, Raphael", "Gao, Zhenyu", "Jiang, Wenxi", "Lu, Yao"]
issued: 2026-03-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.11838"
arxiv: "2603.11838"
accessed: "2026-10-13"
tier: 1
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination","Historical forecasting and lookahead bias"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# DatedGPT: Preventing Lookahead Bias in Large Language Models with Time-Aware Pretraining

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2603.11838v2). Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Academic resource preprint with developer incentives. Text and appendices read; checkpoints and trading results not reproduced.

## Facts

- Twelve 1.3B models use approximately 100B tokens apiece, filtered by Common Crawl crawl date, with annual cutoffs 2013–2024. §§2.1,3.1. Exact excerpt checked: "crawl date" (§1/§2.1 lines70,76,79–80; §3.1 line99). [Read passage](https://arxiv.org/html/2603.11838v2). As of 2026-07-23; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Instruction data uses modern Qwen3 for selection and DeepSeekV4 for QA generation, restricting output vocabulary to source words plus a function word set. §2.2. Exact excerpt checked: "function word set" (§2.2 lines87–92). [Read passage](https://arxiv.org/html/2603.11838v2). As of 2026-07-23; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Authors argue dated pretraining and constrained instruction tuning prevent lookahead. Useful vintage comparisons; prevention claims are stronger than demonstrated. ^v1

**Dot assessment:** vocabulary restrictions cannot ensure semantic nonleakage because words can be recombined using later knowledge. Modern document selection and FineWeb-Edu filtering also need temporal auditing. Perplexity changes diagnose distributional boundaries, not certify absence of all leakage. Equal token budgets do not equalize vintage content or knowledge quality. The 26.4 bp residual-signal coefficient is not the simple difference between reported portfolio returns. Transaction-cost-adjusted implementability is unestablished. Tables 1 and 7 disagree on model scores. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Twelve 1.3B models use approximately 100B tokens apiece, filtered by Common Crawl crawl date, with annual cutoffs 2013–2024. §§2.1,3.1. 
Instruction data uses modern Qwen3 for selection and DeepSeekV4 for QA generation, restricting output vocabulary to source words plus a function word set. §2.2. 
On 61,290 firm-day headlines, the temporally matched instruction model has Sharpe 3.20 versus 3.65 for its 2024 vintage applied retrospectively. Table 3, §4.3; the portfolio is equal-weighted long-short.

Authors argue dated pretraining and constrained instruction tuning prevent lookahead. Useful vintage comparisons; prevention claims are stronger than demonstrated. 

**Dot assessment:** vocabulary restrictions cannot ensure semantic nonleakage because words can be recombined using later knowledge. Modern document selection and FineWeb-Edu filtering also need temporal auditing. Perplexity changes diagnose distributional boundaries, not certify absence of all leakage. Equal token budgets do not equalize vintage content or knowledge quality. The 26.4 bp residual-signal coefficient is not the simple difference between reported portfolio returns. Transaction-cost-adjusted implementability is unestablished. Tables 1 and 7 disagree on model scores.

Academic resource preprint with developer incentives. Text and appendices read; checkpoints and trading results not reproduced.

## Key numbers

- Twelve 1.3B models use approximately 100B tokens apiece, filtered by Common Crawl crawl date, with annual cutoffs 2013–2024. §§2.1,3.1. (Checked f1; §1/§2.1 lines70,76,79–80; §3.1 line99.)
- Instruction data uses modern Qwen3 for selection and DeepSeekV4 for QA generation, restricting output vocabulary to source words plus a function word set. §2.2. (Checked f2; §2.2 lines87–92.)

## Methods and limits

Importer scope: Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

## Retained draft observations

- **Dot draft; not sampled in this import.** On 61,290 firm-day headlines, the temporally matched instruction model has Sharpe 3.20 versus 3.65 for its 2024 vintage applied retrospectively. Table 3, §4.3; the portfolio is equal-weighted long-short. ^f3

## Source check

Two sampled Facts only; no independent replication.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2603.11838) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2603.11838\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Yan, Yutong","Tang, Raphael","Gao, Zhenyu","Jiang, Wenxi","Lu, Yao"]. Previous issued: "2026-03-12". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.

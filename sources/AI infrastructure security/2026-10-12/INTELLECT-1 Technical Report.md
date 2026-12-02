---
type: source
kind: paper
title: "INTELLECT-1 Technical Report"
author: ["Jaghouar, Sami", "Ong, Jack Min", "Basra, Manveer", "Obeid, Fares", "Straube, Jannik", "Keiblinger, Michael", "Bakouch, Elie", "Atkins, Lucas", "Panahi, Maziyar", "Goddard, Charles", "Ryabinin, Max", "Hagemann, Johannes"]
issued: 2024-12-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2412.01152"
doi: "10.48550/arXiv.2412.01152"
arxiv: "2412.01152"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# INTELLECT-1 Technical Report

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2412.01152v1), introduction, framework, §3.2 and evaluations; original source behind the governance review. Full text of v1 (19 pages; the only version; CC BY 4.0), made by the claude-1 fulltext pass on 2026-10-12, which rechecked both quotes below: INTELLECT-1 Technical Report - Full text.

**Who is behind it.** Prime Intellect, Hugging Face, Arcee AI and Together AI developers grading their own system. Compute was contributed by sponsors.

## Facts

- A 10B model trained on 1T tokens used up to 112 H100s (§1): "up to 112 H100 GPUs simultaneously". December 2024; original report. ^f1
- Table 2 reports communication-free time fractions of 95.7% within the USA and 83.0% globally: "proportion of time the training is not communicating" (§3.2). December 2024; original measurements, not FLOP utilization. ^f2

## Views

- Jaghouar and colleagues favor pooled community training but acknowledge lagging contemporary state-of-the-art models (end of §3.6, p. 15; §4). ^v1

## Summary

Dispersing training does not automatically make hardware unproductive. The engineering question is how much useful work remains after synchronization and failures, and the strategic question is whether the resulting capability can threaten the intended equilibrium.

A GPU can spend most of its time computing while achieving substantially less than its advertised peak arithmetic rate. It can also execute a different amount of learning work than a centralized baseline needs to reach a given capability. A time-utilization figure therefore cannot establish either learning efficiency or total dollar cost.

For a threshold pilot, this source suggests a concrete stress case: cooperative multi-site training whose local jobs are visible but whose common project might be missed. Test whether the provider records can establish that project without reading private data, and whether contributor churn breaks attribution. The experiment should compare full training progress rather than just communication volume.

The report does not demonstrate concealment. Its relevance is that a useful technical system exists against which concealment hypotheses can be tested. Both stronger claims need additional evidence.

## Key numbers

- Communication-only rental multiplier, this lane's calculation from f2: 1/0.957 ≈ 1.045; 1/0.83 ≈ 1.205.
- These are roughly 4.5% and 20.5% penalties relative to a zero-communication baseline.

## Methods and limits

Table 2 compares site layouts; the model used local FSDP and cross-site DiLoCo. These multipliers exclude learning efficiency, concealment, pricing and other overhead. Table 2 says 36.0% global MFU while adjacent prose says 36.2%. §3.1 says all-reduce took about 2 minutes (US) and 10 minutes (global), "limiting communication between nodes to just 2-10% of the total training time", but Table 2's median all-reduce times (103 s and 469 s) and utilisation figures imply roughly 4% and 17%.

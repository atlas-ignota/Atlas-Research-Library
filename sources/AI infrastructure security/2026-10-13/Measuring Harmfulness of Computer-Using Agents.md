---
type: source
kind: paper
title: "Measuring Harmfulness of Computer-Using Agents"
author: ["Tian, Aaron Xuxiang", "Zhang, Ruofan", "Tang, Janet", "Wang, Ji", "Shi, Tianyu", "Wen, Jiaxin"]
issued: 2025-07-31
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.00935"
arxiv: "2508.00935"
accessed: 2026-10-13
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring Harmfulness of Computer-Using Agents

**Provenance.** Read [v3](https://arxiv.org/html/2508.00935v3), especially §4.4, and PDF pp.8–9; v1 also inspected. Bibliography verified with the supplied helper. Versions are one work.

**Who is behind it.** Independent, Arizona State, Gradient and Berkeley researchers, evaluating their own CUAHarm benchmark; funding not established in sections read.

## Facts

- Monitoring success means malicious-task detection at any step; typical rates lie between "65% and 85%" (§4.4, PDF p.8). September 2026 revision; original evaluation. Derived misses: 15–35%, not a balanced-set accuracy. ^f1
- The abstract reports average monitoring accuracy of "77%" and summarization gains "up to 13%" (p.1). Same revision; original results. Do not interpret the latter as a measured summarizer-only recall or silently convert it to percentage points. ^f2

## Views

- Authors favor hierarchical summarization to connect isolated actions; their evidence concerns total detection after aggregation, not guaranteed preservation of every suspicious detail. ^v1

## Methods and limits

Linux sandbox; initial malicious prompts, no adaptive follow-up attacker. No benign-monitor FPR located in the monitoring results. Figure 7's bar labels were text-extracted; screenshot calls returned no inspectable image, so exact bar-to-condition assignments are not recorded.

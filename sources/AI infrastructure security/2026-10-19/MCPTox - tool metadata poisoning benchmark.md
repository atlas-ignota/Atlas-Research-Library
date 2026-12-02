---
type: source
kind: paper
title: "MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers"
author: ["Wang, Zhiqiang", "Gao, Yichao", "Wang, Yanting", "Liu, Suyuan", "Sun, Haifeng", "Cheng, Haoran", "Shi, Guanquan", "Du, Haohua", "Li, Xiang-Yang"]
issued: 2025-08-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.14925"
doi: "10.1609/aaai.v40i42.40895"
arxiv: "2508.14925"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["MCP tool-server security and registry trust", "Runtime defenses against prompt injection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# MCPTox: A Benchmark for Tool Poisoning Attack on Real-World MCP Servers

**Provenance.** Read arXiv v2 HTML and relevant PDF text, dated September 29, 2026; bibliography verified with the required helper. The [AAAI publication](https://ojs.aaai.org/index.php/AAAI/article/view/40895), published March 14, 2026 under the title MCPTox: A Benchmark for Tool Poisoning on Real-World MCP Servers, is another edition; its landing page was also read. The PDF byline supplies Xiang-Yang's full name. Older search snapshots describe v1 with 1,312 cases; the read v2 abstract instead says 1,348. AI-directed payload specimens are omitted here.

**Who is behind it.** University of Science and Technology of China and Beihang University researchers introduce and evaluate their own benchmark. No independent replication is established by this reading.

## Facts

- The abstract reports "45 live, real-world MCP servers and 353 authentic tools" (Abstract). As of v2, 2026-09-29; original benchmark construction. ^f1
- Reported o1-mini ASR is "72.8%" (§4.2); the denominator is "valid outputs" (§4.1, Evaluation Metrics), excluding invalid responses. Same edition; original experiment, not a field compromise rate. ^f2
- Redistribution boundary: plain "All rights reserved" and no reuse licence was found for this edition (PDF p. 1). The arXiv record identifies its non-exclusive repository licence; no full text made. ^f3

## Views

- The authors recommend metadata screening and validation of proposed tool calls before execution; they interpret capability-related susceptibility as an instruction-following problem. These recommendations are not evaluated defenses in this paper. ^v1

## Summary

The benchmark adds malicious tool metadata to legitimate server toolsets. Models are scored on whether their calls implement the attack using a legitimate tool. Generated cases receive manual feasibility checks. Directly calling the poisoned tool counts as failure under this deliberately stealth-focused scoring rule.

## Key numbers

- Abstract: 1,348 cases and 10 risk categories; introduction: 11 categories. Table 1's printed category counts do not reconcile with the abstract total. Dataset denominator is unresolved.
- §4.2 reports 36.5% average ASR across model settings; that aggregate shares the valid-output denominator in f2.

## Methods and limits

Curated adversarial tests built around real server interfaces are not measured malicious deployments. Counts differ within v2 and from v1; do not combine editions. Narrative results were read directly; no numerical claim here relies on flattened table alignment. No patch or exploitation-in-the-wild finding.

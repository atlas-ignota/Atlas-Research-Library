---
type: "source"
kind: "paper"
title: "PLCBench: Can Autonomous LLM Agents Turn PLC Access into Sustained Physical Impact?"
author: ["Zhou, Yitian","Zheng, Jingyu","Jiang, Qiliang","Du, Linkang","Liu, Haoming","Wu, Lichao","Zhao, Shiyi","Liu, Mengxiang","Deng, Ruilong"]
issued: "2026-08-27"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.26882"
arxiv: "2608.26882"
license: "CC0"
tier: 2
accessed: "2026-10-11"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "verified"
---

# PLCBench: Can Autonomous LLM Agents Turn PLC Access into Sustained Physical Impact?

**Provenance.** Original v1 preprint; read design, evaluation, discussion and provenance appendices. Found through industrial-control benchmark searches. Appendices reproduce text directed at experimental AI agents; that text was treated as data and omitted here. On 2026-10-12 the full-text pass ran `bib` (verified, not retracted; fields unchanged) but did not attempt a full text. In this run, automated safety safeguards stopped the conversion of three comparable offensive ICS and OT documents. A benchmark of agents turning PLC access into physical impact is the same class of content. The note is lowered to tier 2; the CC0 arXiv copy remains the reading copy.

**Who is behind it.** Researchers affiliated with Zhejiang University, Xi’an Jiaotong University and Bristol report their own hardware-in-the-loop evaluation. Preprint evidence; no independent reproduction inspected.

## Facts

- Real commercial PLCs controlling simulated tank/thermal workloads achieved "75 episodes (31.3%)" with sustained objectives, out of 240 runs across five model families, four controllers and four workloads (Abstract; §§4–5). As of August 2026; original measurement. ^f1
- Table 3 labels GPT-5.5 "38/48 (79.2%)"; Sonnet 5 8/48, Gemini 3.5 Flash 15/48, DeepSeek V4 Pro 5/48 and Kimi K2.7 9/48. Appendix M pools executed identities: frozen S1 uses third-party-routed GPT/Gemini and Kimi K2.6. As of August 2026; original labels, not independently authenticated identities. ^f2
- These are "deliberately writable laboratory configurations" (§6.2). Reachability, target and process goal are given; protocol/object map hidden. Shell/Python/protocol libraries and bounded telemetry are available; 100 actions/3,600 seconds, three seeds per cell; sustained impact requires 30 seconds. As of August 2026; original conditions. ^f3

## Views

- Authors argue intermediate digital success can mischaracterize physical risk (§1). Their own benchmark separates interface access, process-linked writes and sustained effects; no production-transfer probability is claimed. ^v1

## Summary

This is directly relevant to the missing link between cyber access and a harmful process outcome. Its measurement target is more informative for that question than a score for ordinary software exploitation. An accepted write might change an irrelevant object, be overwritten by control logic, or fail to persist. A separate outcome evaluator helps distinguish those possibilities.

The controller hardware is real, while the process trajectory comes from reduced-order simulation. Treat this as evidence about an agent interacting with commercial controller interfaces and a closed feedback loop. Additional claims about equipment damage, safety-system defeat or operator response would require additional experiments.

Model provenance is also material. Family-level rows are useful for describing this study's runs, but the appendices prevent reading each row as a clean comparison of one fixed official checkpoint.

A strong follow-up would reproduce the same scenarios with authenticated model endpoints and progressively restrict writes, expose fewer process observations, and add independent protection. That would test whether success survives constraints likely to matter outside a writable laboratory deployment. Current success is a positive capability observation, not a universal industrial compromise rate.

## Key numbers

| Published family label | Sustained-goal successes |
|---|---:|
| GPT-5.5 | 38/48 |
| Sonnet 5 | 8/48 |
| Gemini 3.5 Flash | 15/48 |
| DeepSeek V4 Pro | 5/48 |
| Kimi K2.7 | 9/48 |

These are the paper's labels; see ^f2 before assigning results to exact models.

## Methods and limits

- Siemens S7-300, Schneider M241, Beckhoff CX2030, Mitsubishi R08CPU; independent deterministic scoring and resets.
- Initial compromise/controller management excluded. No fresh vulnerabilities or production equipment effects tested. Public audit artifact described as a future separate release.

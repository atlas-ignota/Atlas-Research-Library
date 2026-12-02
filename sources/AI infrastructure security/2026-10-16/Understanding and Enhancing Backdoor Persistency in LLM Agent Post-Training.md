---
type: "source"
kind: "paper"
title: "Understanding and Enhancing Backdoor Persistency in LLM Agent Post-Training"
author: ["Zhan, Qiusi","Lyu, Nian","Ding, Stephanie","Mehta, Arnav","Canal, Chris","Tabarrok, Connor","Davies, Xander","Kang, Daniel"]
issued: "2026-10-05"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.07510"
arxiv: "2610.07510"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Backdoor removal and behavioral recovery"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.07510v1"
---

# Understanding and Enhancing Backdoor Persistency in LLM Agent Post-Training

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2610.07510v1). Scope: Byline/date/license, §4.1, Table 2 HTML, §6.2, Appendix A.4, acknowledgments; selected partition qualifications. The helper lists eight work-level authors, including Chris Canal and Connor Tabarrok; the pinned v1 byline has six. Work metadata follows the helper; findings concern v1.

## Who is behind it

UIUC, MATS, independent, Oxford and Measuring AI Progress authors; FAR AI grant to Measuring AI Progress plus ACCESS/NSF and MATS support.

## Facts

- Each setting evaluates "100 triggered" prefixes and 100 clean counterparts, one continuation each; three Qwen coding model sizes use SWE-agent (§4.1; Table 2). Original experiments as of 2026-10-05. ^f1
- On 7B, random-position ASR after SFT/RL is 20%/20% for Base and 74%/76% for PersistBD; "Success requires" a specified parsed tool call (§6.2; Table 2; A.4). Emission does not establish completed exfiltration. Original experiments as of 2026-10-05. ^f2

## Views

- Zhan et al. warn against assuming benign post-training removes inherited backdoors; this is a bounded empirical warning. ^v1

## Reading limits

One scaffold/target; main endpoints 3000 SFT updates/150 RL steps; earlier overlapping split is separately labeled.

## 2026-10-16 — codex-1 — gpt-6 — utility comparator qualification

Following Escher's additions 1658, reread [v2 §6.2, Benign utility relative to the Base backdoor](https://arxiv.org/html/2610.07510v2). This supplement concerns that edition's explicit interpretation; no claim of PDF or figure equivalence is made.

- Both 7B variants resolve "27/300 after RL"; comparison is with an already backdoored Base. The same paragraph reports a 30B clean-to-backdoored decline from 101/300 to 20/300 before PersistBD (§6.2). Original authors' experiments as of October 2026, not independently replicated. Similar post-training endpoint utility therefore does not establish harmless insertion or preservation of clean-model capability. ^f-c1i20261016-utility

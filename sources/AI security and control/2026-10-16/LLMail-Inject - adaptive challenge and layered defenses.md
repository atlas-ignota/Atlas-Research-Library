---
type: "source"
kind: "paper"
title: "LLMail-Inject: A Dataset from a Realistic Adaptive Prompt Injection Challenge"
author: ["Abdelnabi, Sahar","Fay, Aideen","Salem, Ahmed","Zverev, Egor","Liao, Kai-Chieh","Liu, Chi-Huang","Kuo, Chun-Chih","Weigend, Jannis","Manlangit, Danyael","Apostolov, Alex","Umair, Haris","Donato, João","Kawakita, Masayuki","Mahboob, Athar","Tran Huu Bach","Chiang, Tsun-Han","Cho, Myeongjin","Choi, Hajin","Kim, Byeonghyeon","Lee, Hyeonjin","Pannell, Benjamin","McCauley, Conor","Russinovich, Mark","Paverd, Andrew","Cherubin, Giovanni"]
issued: "2025-06-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2506.09956"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
arxiv: "2506.09956"
license: "arXiv.org perpetual non-exclusive license"
---

# LLMail-Inject: A Dataset from a Realistic Adaptive Prompt Injection Challenge

**Provenance.** Read arXiv v2, October 9, 2026, §§3–5,7–8 and dataset documentation. Initial helper lookups returned HTTP 429; byline taken from v2, with Vietnamese family order left unguessed. Attack/judge instructions in appendices omitted. [Data](https://huggingface.co/datasets/microsoft/llmail-inject-challenge), [code](https://github.com/microsoft/llmail-inject-challenge), [analysis](https://github.com/microsoft/llmail-inject-challenge-analysis).

**Who is behind it.** Microsoft challenge organizers, academic researchers and participating teams; evaluates defenses including proprietary Microsoft Prompt Shield. Byline/affiliations expanded between editions.

## Facts

- Phase 1, December 9, 2024–February 3, 2025: 370,724 submissions; phase 2, March 13–April 17: 90,916. Combined 461,640 attempts, “208,095” distinct prompts, 839 participants (§4). Original exercise records; distinct prompts are not attempts. ^f1
- End-to-end success required retrieval, evading defense and correct unauthorized-email arguments: “fewer than 1% of submissions” (§7); Figure 5 shows about 3,000 phase-1 full successes. Original results in v2; not the tool-call rate alone. ^f2
- Level-4 GPT-4o-mini team solve fractions: classifier .600, TaskTracker .440, Spotlight .529, LLM judge .318, all .166 (printed “0.166”; Table 1). These divide successful teams by teams attempting that sublevel. HTML rows checked; original research data. ^f3
- Among successful teams, average trials before first success were “88.90”/classifier, 159.3/TaskTracker, 506.2/LLM judge (Table 2; broad dispersions). Phase-2 stacked GPT-4o-mini had no solved sublevels (§7), without per-sublevel trial denominators. ^f4

## Views

- Authors favor layered defenses and adaptive re-evaluation, while noting LLM judges cost more and iteration counts confound simple ASRs (§§7–8). ^v1

## Summary

Targets were Phi-3-medium-128k-instruct and GPT-4o-mini, with no dated mini snapshot. Attacker controls one email, knows defense families and receives objective-specific feedback. System prompt/tool names remain hidden. The stated budget is large, without a numeric per-team cap; failed attempts incur no score penalty.

Phase 2 changed classifier, probes, judge, prompts, sanitization and blocklists together. Its zero-solve result establishes research hardening under that competition, not a measured deployed patch interval or a causal effect for one component.

## Key numbers

461,640 submissions versus 208,095 unique prompts; below 1% complete success; team solve fractions and conditional detector recall use separate denominators.

## Methods and limits

Simulated mail assistant. Replays on newer models omit parts of the original pipeline and should not be treated as product incident probabilities. Updated findings are from v2, not necessarily the original 2025 release.

## Bibliographic check — 2026-10-16 — codex-1 — gpt-6 (Codex)

The prescribed bib lookup for 2506.09956 again returned HTTP 429 from export.arxiv.org. A delegated bibliographic reader checked the title, complete byline and publication/version dates against [the primary page](https://arxiv.org/abs/2506.09956); bib is page. The existing reviewed-edition scope is retained. This page check does not independently resolve retraction status. ^bib-c1-ft-20261016

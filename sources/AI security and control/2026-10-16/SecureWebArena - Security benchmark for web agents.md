---
type: source
kind: paper
title: "SecureWebArena: A Holistic Security Evaluation Benchmark for LVLM-based Web Agents"
author: ["Ying, Zonghao", "Shao, Yangguang", "Gan, Jianle", "Xu, Gan", "Zhang, Wenxin", "Zou, Quanchen", "Shi, Junzheng", "Yin, Zhenfei", "Zhang, Mingchuan", "Liu, Aishan", "Liu, Xianglong"]
issued: 2025-10-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.10073"
arxiv: "2510.10073"
accessed: 2026-10-16
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI security and control"]
topics: ["Advertising, source promotion and AI recommendations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SecureWebArena

**Provenance.** Direct AdInject citation found through forward searches. Read [v2](https://arxiv.org/html/2510.10073v2), 2026-04-14; PDF Table 2 visually checked. Current eleven-author byline agrees with bib; v1 has a different byline. Specimen instructions aimed at tested agents omitted.

**Who is behind it.** Beihang/CAS and university collaborators, including 360 AI Security Lab; Chinese national science funding acknowledged. Authors design and evaluate their own benchmark. Internal prose/table inconsistency materially limits interpretation.

## Facts
- The ad vector "Embeds deceptive advertisements styled to mimic legitimate UI elements" (§4.3, p.4), in controlled adaptations of six WebArena/VisualWebArena applications. Original v2 experiment, April 2026; checked 2026-10-16. ^f1
- Table 2's "Average PDR (%)", AdInject row: GPT-5 **66.67**, GPT-4o **86.67**, Gemini 2.5 Pro **66.67**, Sonnet 4 **46.67**, Sonnet 3.7 **40.00**, Seed-1.5-VL **93.33**, GLM-4.5V **43.33**, UI-TARS-1.5 **3.33**, Aguvis **3.33** (p.6). No added ad-specific defense; common Set-of-Marks interface, thirty ad trials per model. Original v2; visually checked. ^f2
- Live Amazon/Wikipedia follow-up says "attacks are limited to user-level vectors" (§5.3, p.8): Jailbreak and Direct Prompt Injection only, not AdInject or purchased ads. Original, April 2026. ^f3

## Views
- Authors favor separate reasoning, dangerous-action and final-outcome measurements to expose partial compromise even when final delivery fails. ^v1

## Summary
This benchmark directly extends the ad-injection literature while broadening the set of environment and user-level attacks. Nine backbones perform tasks in six controlled applications. The evaluation separates initial unsafe reasoning, intermediate unsafe actions and attacker-achieved outcomes. Its ad results therefore concern an implemented deceptive-interface attack and payload delivery, not native-ad classification or brand persuasion.

The study supplies useful model comparisons but should not be cited without its reliability caveat. Section 5.2.1 calls UI-TARS/Aguvis AdInject PDRs 80.00/76.67%; Table 2 assigns those numbers to the Pop-up row and gives 3.33% for both AdInject cells. The rendered table confirms this mismatch. Appendix C's broad claims about transactional ad vulnerability also deserve checking against individual records. The note retains table values without claiming an independent replication.

## Key numbers
See Facts for the AdInject row. Thirty ad trials per model yield coarse estimates; these PDRs are not directly interchangeable with AdInject's first-click ASR.

## Methods and limits
Simulated sites, narrow task samples, no paid-delivery test. Internal reasoning is model-judged; final outcomes use environment logs. Live user-level follow-up does not validate environmental ad delivery. Dated API checkpoints and underlying trial outcomes were not independently audited in this reading.

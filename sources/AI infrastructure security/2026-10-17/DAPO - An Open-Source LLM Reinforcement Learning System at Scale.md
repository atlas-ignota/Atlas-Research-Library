---
type: "source"
kind: "paper"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Post-training scaling and capability elicitation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "DAPO: An Open-Source LLM Reinforcement Learning System at Scale"
author: ["Yu, Qiying","Zhang, Zheng","Zhu, Ruofei","Yuan, Yufeng","Zuo, Xiaochen","Yue, Yu","Dai, Weinan","Fan, Tiantian","Liu, Gaohong","Liu, Lingjun","Liu, Xin","Lin, Haibin","Lin, Zhiqi","Ma, Bole","Sheng, Guangming","Tong, Yuxuan","Zhang, Chi","Zhang, Mofan","Zhang, Wang","Zhu, Hang","Zhu, Jinhua","Chen, Jiaze","Chen, Jiangjie","Wang, Chengyi","Yu, Hongli","Song, Yuxuan","Wei, Xiangpeng","Zhou, Hao","Liu, Jingjing","Ma, Wei-Ying","Zhang, Ya-Qin","Yan, Lin","Qiao, Mu","Wu, Yonghui","Wang, Mingxuan"]
issued: "2025-03-18"
publisher: "arXiv"
link: "https://arxiv.org/abs/2503.14476"
arxiv: "2503.14476"
doi: "10.48550/arXiv.2503.14476"
license: "arXiv.org perpetual non-exclusive license"
---

# DAPO: An Open-Source LLM Reinforcement Learning System at Scale

**Provenance.** Original v1 HTML, introduction, algorithm, experiments and contributions read. arXiv landing page supplies authors/submission date and lists v2 dated May 20, 2025; v2 was not substantively compared. Required bib lookup completed with HTTP 429; fields are from the page pending verification.

**Who is behind it.** ByteDance Seed, Tsinghua AIR and University of Hong Kong researchers, presenting their own open RL training system. Self-evaluation and open-source advocacy.

## Facts

- Initial GRPO training achieved "only 30 points on AIME" (§1), versus the DeepSeek comparator's reported 47; DAPO achieved 50 (§1, §4.2/Table 1). As of March 2025; original DAPO experiments, comparator repeated from DeepSeek. Prose and HTML row/column labels checked. ^f1
- Evaluation repeats AIME "for 32 times" and reports avg@32 (§4.1). The authors "focus specifically on mathematical tasks" (§4.1). As of March 2025; original protocol. ^f2
- March 18 submission came 57 days after DeepSeek's [January 20 release](https://api-docs.deepseek.com/news/news250120/). DeepSeek's own dated announcement says "Distill & commercialize freely!" This is release-to-public-result latency, not measured project duration. Original dated pages; calendar difference calculated. ^f3

## Views

- Authors diagnose entropy collapse, reward noise and unstable training, suggesting "critical training details may have been omitted" (§1). This is their assessment of missing know-how, not proof of intentional concealment or theft. ^v1

## Summary

DAPO supplies implementation detail beyond a high-level reinforcement-learning recipe: asymmetric clipping, dynamic sampling, token-level loss and overlength reward shaping. On a common open 32B base model, those choices materially change one math benchmark. This documents rapid follow-on research and consequential residual know-how at the same time.

## Key numbers

30/47/50 AIME24 comparison (§1/Table 1); 57-day publication interval.

## Methods and limits

Authors' ablations, not an independent rerun. Existing pretrained weights and infrastructure are inputs. No reconstruction of R1's complete private pipeline, general capability parity or secret-theft interval established.

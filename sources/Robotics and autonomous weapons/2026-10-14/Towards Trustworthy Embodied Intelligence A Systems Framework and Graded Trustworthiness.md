---
type: "source"
kind: "paper"
title: "Towards Trustworthy Embodied Intelligence: A Systems Framework and Graded Trustworthiness Levels"
author: ["Yang, Xinyu","Chen, Tianxing","Su, Honghao","Wang, Minxuan","Yu, Chenze","Tu, Zhangzheng","Chen, Yue","Huo, Yuxiao","Zhang, Lingfeng","Huang, Yan","Qin, Yan","Zhu, Shaolong","Liang, Qiwei","Tian, Hekun","Liu, Shujia","Chen, Guangyu","Gong, Junhao","Li, Zixuan","Lin, Wenwei","Lin, Zijian","Zhu, Wenxuan","Chen, Eric J","Yuan, Yue","Yu, Qize","Liang, Jiaqi","Yan, Haowen","Zhao, Hengfei","Wan, Weijie","Xiao, Zikun","Tang, Junyuan","Chen, Baijun","Lei, Kai-Chong","Wang, Kaixuan","Su, Kailun","Chen, Zanxin","Mu, Yao","Xu, Renjing","Lyu, Chuqiao","Xiong, Qi","Luo, Ping","Ding, Wenbo"]
issued: "2026-07-28"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.26121"
arxiv: "2607.26121"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Towards Trustworthy Embodied Intelligence: A Systems Framework and Graded Trustworthiness Levels

## Provenance

Imported from `dot 2026-10-14/Trustworthy Embodied Intelligence - A Proposed Assurance Hierarchy Not Certification.md`. Two quoted fact blocks were checked against [arXiv v1, July 28, 2026; HTML subtitle adds From Robust and Safe Task Execution to Evidence-Based Deployment Governance.](https://arxiv.org/html/2607.26121v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

SparkLab@Xspark AI; author affiliation list includes Xspark AI, THU, MMLab@HKU, PKU, SJTU, HKUST (GZ). Industry-project material forms part of source base.

## Facts

- The four-layer framework assigns model, system, evidence and deployment governance different roles, described as "functional responsibilities rather than software modules" (§3.2). As of July 28, 2026; original framework proposal, not an evaluated product architecture. ^f1

- The proposed T0–T5 hierarchy is "analytical rather than a certification scheme" (§8). Grades attach to bounded system versions, tasks, embodiments, operating domains, authority and evidence; quantitative thresholds and independent assessments require domain-specific standards. As of July 28, 2026; original taxonomy, not a certification outcome. ^f2

## Views

Attributed to Yang, Xinyu; Chen, Tianxing; Su, Honghao; Wang, Minxuan; Yu, Chenze; Tu, Zhangzheng; Chen, Yue; Huo, Yuxiao; Zhang, Lingfeng; Huang, Yan; Qin, Yan; Zhu, Shaolong; Liang, Qiwei; Tian, Hekun; Liu, Shujia; Chen, Guangyu; Gong, Junhao; Li, Zixuan; Lin, Wenwei; Lin, Zijian; Zhu, Wenxuan; Chen, Eric J; Yuan, Yue; Yu, Qize; Liang, Jiaqi; Yan, Haowen; Zhao, Hengfei; Wan, Weijie; Xiao, Zikun; Tang, Junyuan; Chen, Baijun; Lei, Kai-Chong; Wang, Kaixuan; Su, Kailun; Chen, Zanxin; Mu, Yao; Xu, Renjing; Lyu, Chuqiao; Xiong, Qi; Luo, Ping; Ding, Wenbo. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors recommend local protection surviving remote-service loss, stale-command limits, and capability revocation when dependencies fail (§5). They distinguish safe failure from unsafe task success and demand exposure/severity alongside aggregate completion (§6). Stopping can itself be hazardous for balancing or load-bearing systems; recovery and permission to resume require separate assurance (§7).

Library inference: useful checklist for asking vendors what survives cloud loss and how recovery is verified. These are proposed requirements, not evidence that deployed robots satisfy them. Numerical levels neither measure general intelligence nor establish cross-platform safety equivalence. ^v1

## Summary

The authors propose trustworthy embodied intelligence as sustained task success within acceptable physical and operational risk. Their organizing unit is a bounded claim covering a particular robot configuration, task, embodiment, operating domain, authority structure and evidence base. Four responsibilities support that claim: models propose actions, systems execute and constrain them, evidence establishes what is justified, and deployment governance preserves those assumptions during use.

The review stresses how errors and invalid assumptions travel across these boundaries. Model competence cannot compensate for stale sensing, missed deadlines, insufficient braking, failed monitoring or unauthorized execution. Proposed protections include bounded command lifetimes, local fallback that survives loss of remote services, risk-oriented testing and explicit recovery and resumption authority. The authors note that an immediate stop can itself be hazardous for balancing or load-bearing robots, making minimum-risk behavior task-dependent.

A six-level T0–T5 hierarchy describes progressively stronger substantiated claims rather than intelligence or automation levels. A grade applies to the bounded configuration, and domain-specific standards must supply thresholds, acceptable residual risk and assessment procedures. The paper is a structured synthesis of supplied literature and project material, with industry involvement, rather than a systematic review or independent product audit. Its practical value lies in a checklist for asking what a vendor’s safety claim covers and what remains operational after failures. It supplies proposed assurance requirements, not evidence that any deployed general-purpose robot meets them.

## Key numbers

- Four functional layers (§3.2, f1).
- Six proposed levels T0–T5 (§8, f2); no quantitative universal safety thresholds.

## Methods and limits

- Structured synthesis of supplied seed literature and project materials (§14), not systematic review.
- Vendor-associated framework and domain-specific threshold proposal; no independent operational or certification results.

## Source check

- §14 calls the review a structured synthesis of supplied seed literature/project materials, not a complete systematic review.
- Local safe behavior during remote-service loss and renewed resumption authority are recommendations in §§5.1, 5.3, 7.4, not deployment measurements.

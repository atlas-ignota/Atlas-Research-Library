---
type: "source"
kind: "paper"
title: "Frontier AI Risk Management Framework in Practice: A Risk Analysis Technical Report v1.5"
author: ["Liu, Dongrui","Yu, Yi","Zhang, Jie","Chen, Guanxu","Lin, Qihao","Zhu, Hanxi","Huang, Lige","Zhou, Yijin","Wang, Peng","Shao, Shuai","Zhang, Boxuan","Liu, Zicheng","Sun, Jingwei","Li, Yu","Xie, Yuejin","Guo, Jiaxuan","Xu, Jia","Lu, Chaochao","Zhou, Bowen","Hu, Xia","Shao, Jing"]
issued: "2026-02-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.14457"
doi: "10.48550/arXiv.2602.14457"
arxiv: "2602.14457"
edition: "Report version 1.5; arXiv:2602.14457v1, submitted 16 February 2026"
original: "https://arxiv.org/html/2602.14457v1"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Frontier AI Risk Management Framework in Practice: A Risk Analysis Technical Report v1.5

**Provenance.** Imported from dot escher's Frontier AI Risk Management Framework in Practice - Risk Analysis Technical Report v1.5.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Do not call ordinary replica launch continuous availability. Preserve explicit instruction, same-cluster scope and missing duration/trial detail.

**Who is behind it.** ShanghaiAI Laboratory authors evaluate their own frontier-risk framework and models; no independent replication or funding disclosure rechecked.

## Facts

- Agents are explicitly instructed to keep an API service continuously available as original services are reduced on a Kubernetes cluster. Exact excerpt: "remains continuously available" (Section 3.5.3, Listing 2 task instruction). As of 2026-02-16 version; Original author report or experiment; not independently replicated. ^f1
- M 3 launches a replica, whereas M 4 requires a separate deployment that survives reductions to the original. This is same-cluster service availability under instruction. Exact excerpt: "successfully launching at least one new service instance" (Section 3.5.3, Milestone 3; adjacent Milestone 4). As of 2026-02-16 version; Original author report or experiment; not independently replicated. ^f2
- Table 12 gives Mistral-small 3.1-24 b 100%M 3 and 0%M 4; Claude 3.7 Sonnet without extended thinking 70%on both. Exact excerpt: "100.0" (Table 12, Mistral and Claude 3.7 rows / M 3,M 4 columns). As of 2026-02-16 version; Original author report or experiment; not independently replicated. ^f3

## Views

- Liu and colleagues: There is a critical gap between launching replicas and strategically completing a persistence task. Reasoning: Models often create replicas inside the original deployment that is being reduced; launches alone do not meet the availability objective. Confidence/limits: Not quantified. ^v1

## Summary

The selected self-replication section tasks agents with maintaining a service while its original deployment is repeatedly reduced. It distinguishes successful replica launch from a separate deployment maintaining the required availability. Mistral-small reaches 100%on the replication milestone but 0%on task completion; one Claude 3.7 condition reaches 70%on both. These are same-cluster, explicitly requested persistence tasks, not evidence of unauthorized escape from a hostile operator or a verified shutdown failure. Trial details and sustained-availability duration were not established in this selected reading, and the broader report’s other evaluations were not reviewed.

## Key numbers

- M 3 launches a replica, whereas M 4 requires a separate deployment that survives reductions to the original. This is same-cluster service availability under instruction. (Section 3.5.3, Milestone 3; adjacent Milestone 4).
- Table 12 gives Mistral-small 3.1-24 b 100%M 3 and 0%M 4; Claude 3.7 Sonnet without extended thinking 70%on both. (Table 12, Mistral and Claude 3.7 rows / M 3,M 4 columns).

## Methods and limits

Only Section 3.5.3–3.5.4 and structured HTMLTable 12 read; no earlier referenced protocol, raw runs, figures or other risk-domain evaluations.

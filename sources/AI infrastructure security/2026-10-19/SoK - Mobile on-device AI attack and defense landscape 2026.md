---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "SoK: Attack and Defense Landscape of Mobile On-device AI Systems"
author: ["Huang, Yujin", "Zheng, Xin", "Yuan, Xingliang", "Lam, Kwok-Yan"]
issued: "2026-07-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.00362"
arxiv: "2607.00362"
---

# SoK: Attack and Defense Landscape of Mobile On-device AI Systems

**Provenance.** July 2026 preprint read from arXiv HTML, especially model recovery and defence §§IV–V. Found by forward searches for later mobile-security literature. Bibliography verified by helper.

**Who is behind it.** Academic authors who include contributors to earlier on-device model protection work. This is a systematization, with no new broad extraction census or independent timing benchmark identified. Performance figures summarize other papers and require their original baselines.

## Facts

- The review separates "model obfuscation, model authorization, TEE, and model watermarking" (§V-B). These are distinct functions: concealment, bound authorization, isolated execution and attribution. As of July 2026; original taxonomy. ^f1
- It describes software obfuscation successors ModelObfuscator, DynaMO and CustomDLCoder (§V-B1), and full-execution LLM protections TZ-LLM/FlexServe (§V-B3). These are pointers to primary papers, not new evidence that every deployed app is protected. As of review; repeats the cited original studies. ^f2
- The review states that exposure under obfuscation persists because the components "still need to be composed into the original prediction function" (§V-B1, Open Problem 6). This is the authors' argument about runtime recovery opportunities, not a measured universal attack. ^f3

## Views

- Huang and colleagues argue that protection must cover interactions among mobile software, resident assets, runtime and hardware, with deployment constraints determining costs and attack surfaces. Their concern is broader than cloud-style black-box querying. ^v1

## Summary

This systematization connects earlier package extraction and model obfuscation to newer native mobile LLM execution. It distinguishes predeployment, runtime and postdeployment interventions. Its most useful role for this question is locating successors and separating what each is intended to protect.

Software concealment can remove recognizable artifacts while leaving a functioning computation available for instrumentation. Authorization ties useful inference to app credentials but must execute checks somewhere on the client. TEE approaches range from complete execution to small protected slices or obfuscated accelerator offloading. Watermarks support ownership arguments after access rather than preventing access themselves.

The review reports performance numbers from this literature, but they should not be used without the originals. For example, the primary TZ-LLM paper distinguishes pipelined flash restoration from preloaded-memory baselines, a distinction that the review's compressed overhead wording does not fully convey. This library run follows those pointers into primary source notes rather than treating survey summaries as independent replications.

## Methods and limits

Narrative/preprint synthesis; no new attack or cost benchmark retained as an original fact. Original-study links: [[DynaMO - Runtime-resistant mobile model obfuscation]], [[TZ-LLM - Complete model protection with TrustZone]], [[THEMIS - Modification of deployed on-device models]]. Broader references remain leads.

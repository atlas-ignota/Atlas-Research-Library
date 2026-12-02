---
type: source
kind: post
title: "给 48G 魔改 4090 解锁 PCIe P2P：动态 BAR1 映射的实现"
author: ["Duanyll"]
issued: 2026-07-13
publisher: "duanyll.com"
link: "https://duanyll.com/2026/7/13/4090-48G-P2P/"
license: "CC BY-SA 4.0"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 给 48G 魔改 4090 解锁 PCIe P2P：动态 BAR1 映射的实现

**Provenance.** Personal primary engineering post: English gloss, “Unlocking PCIe P2P on modified 48GB RTX 4090s: implementing dynamic BAR1 mappings.” Found through AI-authored GPU-driver searches; read implementation, hardware validation and AI-use disclosure. [Driver fork](https://github.com/Duanyll/open-gpu-kernel-modules) is linked. The source contains prior prompts aimed at AI readers; those prompts are omitted.

**Who is behind it.** Pseudonymous community developer reporting a custom unsupported NVIDIA driver fork. Relevant evidence is concrete code/hardware work; employer, funding and independent audit not established. Parts of the account and prose were agent-generated.

## Facts

- The author attributes implementation and hardware debugging to "源码调研、实现、上机调试和博客初稿：Claude Opus 4.8" (模型身份披露; translation: source investigation, implementation, hardware debugging and first blog draft). The disclosed work changes BAR1 peer mappings in NVIDIA’s kernel module; Codex reviewed correctness/corruption risks. As of July 13, 2026; original participant disclosure, not independent authorship audit. ^f1

- The custom peer-copy test reports "PASS" after the patch (Platform A, Patch 后), with an eight-GPU machine; Platform B is a four-GPU machine. As of July 2026; original hardware-test report, not a security test. ^f2

## Views

- Duanyll argues that human-directed agents reduce the cost of investigating unfamiliar kernel code while humans retain direction and hardware-risk decisions (AI 使用披露). This is personal experience, not a controlled productivity study. ^v1

## Summary

The fork uses dynamic per-allocation BAR1 mapping to support PCIe peer transfers for memory-expanded consumer GPUs. Mapping ownership and lifetime are consequential parts of the implementation. The post reports validation on an eight-GPU Xeon and four-GPU EPYC system using peer-transfer, NCCL and DDP checks. No formal isolation specification or machine-checked driver proof was identified.

Library inference: this is more directly relevant to security-critical infrastructure authorship than generation of a matrix-multiplication kernel. Peer address translation and DMA mapping affect which device can reach which memory. A real verification target would need to specify those authorities and what happens when mappings are removed or allocation ownership changes.

The experiment does not show tenant isolation: passing data-transfer or training tests establishes useful execution under the tested setup, not inability of a malicious peer to access other memory. Likewise, the presence of real hardware improves the credibility of the engineering account without turning an unsupported fork into a frontier-lab deployment. The source is a concrete lead for specification discovery and a warning against treating all “GPU kernel” work as the same layer of the stack.

## Key numbers

Reported test platforms: eight and four 48GB RTX 4090 GPUs (Platform A/B). These identify tested configurations, not deployment scale or proof coverage.

## Methods and limits

Participant account and linked fork; no local build/replay. Correctness tests and static review, not an adversarial isolation result. No production adoption established.

---
type: "source"
kind: "paper"
title: "Fingerprinting LLMs via Prompt Injection"
author:
  - "Hu, Yuepeng"
  - "Jiang, Zhengyuan"
  - "Li, Mengyuan"
  - "Ahmed, Osama"
  - "Huang, Zhicong"
  - "Hong, Cheng"
  - "Gong, Neil"
issued: "2025-09-29"
publisher: "arXiv"
arxiv: "2509.25448"
link: "http://arxiv.org/abs/2509.25448"
license: "arXiv perpetual non-exclusive licence"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2509.25448"
edition: "Read v3 dated 2026-05-19; issued is first posting 2025-09-29."
written-by: "gpt-6"
---

# Fingerprinting LLMs via Prompt Injection

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2509.25448v3 [cs.CR]19May2026. Source artifacts and independent replication were not audited.

## Who is behind it
The source identifies Duke and Ant Group affiliations and evaluates an author-built fingerprint method; the inspected title is Fingerprinting LLMs via Prompt Injection and LLMPrint is its method name.

## Facts
- For Llama-3-8B on an RTX6000, 300 fingerprint prompts cost about 60 GPU-hours to construct; verification is about 14 seconds in gray-box mode or 28 minutes with 100 black-box queries per prompt. Exact excerpt: "about 60 GPU-hours in total" (§5.5, Fingerprint construction and verification cost). As of 2026-11-05. Original source findings/account. ^f1
- Adaptive attacks are evaluated on suspect models already correctly flagged by LLMPrint, and the authors state that full evasion is possible under white-box access. Exact excerpt: "All attacks target the suspect models correctly flagged by LLMPrint in the original setting." (§5.6 Adaptive Attacks). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Hu, Yuepeng; Jiang, Zhengyuan; Li, Mengyuan; Ahmed, Osama; Huang, Zhicong; Hong, Cheng; Gong, Neil: Hu and colleagues characterize LLMPrint as practical because expensive fingerprint construction is a one-time operation and subsequent verification is cheaper; this is their assessment under the stated hardware and access conditions. (§5.5). ^v1

## Summary
LLMPrint uses optimized prompt-injection responses to fingerprint model ancestry and recognize modified descendants. In the inspected v 3 edition, constructing 300 prompts for Llama 3-8 B on an RTX 6000 costs about 60 GPU-hours; verification is cheaper but depends strongly on gray-box access or black-box query budget. Adaptive attacks target suspect models already detected by the baseline. The authors acknowledge complete white-box evasion when fingerprints and token pairs are known, while weaker attacker knowledge performs less well. This is conditional provenance evidence, not exact checkpoint attestation or proof of custody. Local GPU timings do not establish remote API latency or financial cost. Detector access to base weights, query access to suspects, trusted fingerprints and attacker-knowledge assumptions constrain transfer, and post-attack utility is not established by the reported table.

## Key numbers
- For Llama-3-8B on an RTX6000, 300 fingerprint prompts cost about 60 GPU-hours to construct; verification is about 14 seconds in gray-box mode or 28 minutes with 100 black-box queries per prompt.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.

## 2026-11-06 — codex-1 — gpt-6

Archived LLMPrint - Provenance Fingerprints and Adaptive Evasion Limits - Full text from https://arxiv.org/html/2509.25448v3. Preserved the source note's exact arXiv read edition, all supplied sections, references and appendices. Figures are represented by their original captions; graphics are omitted. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106

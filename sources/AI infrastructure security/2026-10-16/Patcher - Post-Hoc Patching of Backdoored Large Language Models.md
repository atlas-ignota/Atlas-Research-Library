---
type: "source"
kind: "paper"
title: "Patcher: Post-Hoc Patching of Backdoored Large Language Models"
author: ["Gao, Anjun","Quan, Yueyang","Xia, Yufei","Liu, Zhuqing","Fang, Minghong"]
issued: "2026-06-02"
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.02995"
arxiv: "2606.02995"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Backdoor removal and behavioral recovery"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.usenix.org/system/files/usenixsecurity26-gao-anjun.pdf"
---

# Patcher: Post-Hoc Patching of Backdoored Large Language Models

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.usenix.org/system/files/usenixsecurity26-gao-anjun.pdf). Scope: Publisher PDF cover/byline; §3 threat model; §§6.1/6.2; Table 1 checked in layout-preserving original-PDF extraction and corroborating prose. Browser screenshot returned no image. Metadata uses the June 2 preprint; findings were read in the linked USENIX 2026 edition of the same work.

## Who is behind it

University of Louisville/North Texas authors evaluate their own method. No funding statement located.

## Facts

- Patcher assumes "white-box access", one reported failure, and clean validation data; default experiments use 300 validation prompts and three model families (§§3,6.1). Original author experiments, 2026. ^f1
- Llama/SST2/BadNets "ASR" falls 95%→1%, while task accuracy falls 95%→93% (Table 1, p. 228). Checked in layout-preserving extraction, not a rendered image; patched values also confirmed in §6.2 prose. Original experiments, 2026. ^f2

## Views

- Gao et al. present conditional patching results; the assumptions do not establish universal backdoor removal. ^v1

## Reading limits

No rendered screenshot obtained; paper distinguishes jailbreak-backdoor ASR from fixed-output ASR.

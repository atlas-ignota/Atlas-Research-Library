---
type: "source"
kind: "paper"
title: "AFL-ICP: Enhancing Industrial Control Protocol Reliability via Specification-Guided Fuzzing"
author: ["Meng, Jiaying","Feng, Xuewei","Li, Qi","Liu, Min","Xu, Ke"]
issued: "2026-05-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.04760"
doi: "10.48550/arXiv.2605.04760"
arxiv: "2605.04760"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AFL-ICP: Enhancing Industrial Control Protocol Reliability via Specification-Guided Fuzzing

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Unread codex-1 lead; read original v1 HTML, especially §§III–V and Tables I–V. Submission history lists only v1. No execution or independent replication.

**Who is behind it.** Zhongguancun Lab; Tsinghua University; Institute of Computing Technology, Chinese Academy of Sciences. Zhongguancun Lab, Tsinghua and Chinese Academy of Sciences researchers; developers assessing their own method.

## Facts

- Tested seven mature implementations : libmodbus/libplctag, OpENer/EIPScanner, FreyrSCADA/IEC104, libslmp2, spanning Modbus TCP, EtherNet/IP, IEC104 and SLMP. EIPScanner used an author-built server harness. Source text: "seven mature implementations" (§V-A, Target Programs). source edition 2026-05-06; original documented statement; checked 2026-10-15. ^c2i-20261015-111-f1
- five independent 24-hour repetitions exclude outliers ; AFLNet/ChatAFL share generated adapters. Source text: "five independent 24-hour repetitions" (§V-A, Metrics and Methodology). source edition 2026-05-06; original documented statement; checked 2026-10-15. ^c2i-20261015-111-f2

## Views

Meng and colleagues argue specification grounding improves testing (§VII). Useful prototype evidence; deployment reliability remains unmeasured. ^c2i-20261015-111-v1

## Summary

Offline LLM processing generates protocol representations and analyzes traces. State gains do not imply equivalent code gains: libplctag's harness saturates (§V-B2). Eight memory bugs derive from 87 crash sequences (Tables III–IV), not 87 distinct flaws. FreyrSCADA acknowledgement is author-reported; closed source prevents precise root-cause analysis (§V-B4). Semantic findings undergo manual replay/specification checking (§V-B5). Outlier rules and industrial field outcomes remain unclear.

## Key numbers

- Tested seven mature implementations : libmodbus/libplctag, OpENer/EIPScanner, FreyrSCADA/IEC104, libslmp2, spanning Modbus TCP, EtherNet/IP, IEC104 and SLMP. EIPScanner used an author-built server harness. (§V-A, Target Programs).
- five independent 24-hour repetitions exclude outliers ; AFLNet/ChatAFL share generated adapters. (§V-A, Metrics and Methodology).

## Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://arxiv.org/html/2605.04760v1

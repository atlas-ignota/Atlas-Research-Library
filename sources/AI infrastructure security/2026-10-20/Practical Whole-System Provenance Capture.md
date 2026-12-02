---
type: "source"
kind: "paper"
title: "Practical whole-system provenance capture"
author: ["Pasquier, Thomas","Han, Xueyuan","Goldstein, Mark","Moyer, Thomas","Eyers, David","Seltzer, Margo","Bacon, Jean"]
issued: "2017-09-24"
publisher: "Proceedings of the 2017 Symposium on Cloud Computing"
link: "https://doi.org/10.1145/3127479.3129249"
doi: "10.1145/3127479.3129249"
original: "https://www.seltzer.com/assets/publications/Practical-Whole-System-Provenance-Capture.pdf"
version: "Read edition shown as 2017; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Practical Whole-System Provenance Capture

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Practical Whole-System Provenance Capture.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.seltzer.com/assets/publications/Practical-Whole-System-Provenance-Capture.pdf); this is a source reading, without experimental replication.

## Who is behind it

Academic systems researchers, including PASS/LPM contributors, evaluating their own CamFlow implementation.

## Facts

- CamFlow excludes the user-space provenance recorder itself from capture to avoid infinite recording loops. Exact excerpt: "The provenance service itself is marked as opaque" (section 4.4). As of 2017. Original implementation description. ^f1
- The authors explicitly state tailoring capture can remove completeness guarantees. Exact excerpt: "no longer guaranteed to be complete" (section 5, after capture-policy description). As of 2017. Original design limitation. ^f2

## Views

- The authors favor configurable capture scope to support applications and adoption, while requiring users to understand which information their application needs. ^v1

## Summary

CamFlow captures provenance through kernel mechanisms and exposes the records to user-space services and downstream applications. It offers whole-system and selective modes, with opaque objects excluded and policies capable of filtering nodes, edges and propagation. This makes capture volume adaptable but changes the completeness claim: the authors explicitly warn that tailoring may omit information needed by an application. The recorder itself is opaque to prevent recursion. The paper separates capture from storage and does not establish durable fail-closed commitment. Its discussion notes a later LSM coverage patch used in CamFlow versions at least 0.3.3 and says a formal or empirical completeness demonstration remains outside scope.

## Methods and limits

PDF front matter, capture-to-user-space section 4.4, tailoring section 5, and completeness discussion 6.4.

Author-hosted paper includes ResearchGate cover. GPL-3.0 applies to software, not article. No independent capture-completeness validation or saturation/recovery tests checked.

## Import checks and corrections

- Do not treat GPL-3.0 software licence as permission to reproduce ACM article.
- Distinct from 2018 runtime-analysis work.

**Full-text handling.** ACM notice requires prior specific permission and/or a fee for republication/server posting/redistribution; no article open licence stated.

## Source and versions

- Same-work preprint route reported by bib; not read in this run: https://arxiv.org/abs/1711.05296

- https://www.seltzer.com/assets/publications/Practical-Whole-System-Provenance-Capture.pdf

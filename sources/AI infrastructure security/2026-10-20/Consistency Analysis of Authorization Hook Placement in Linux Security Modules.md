---
type: "source"
kind: "paper"
title: "Consistency analysis of authorization hook placement in the Linux security modules framework"
author: ["Jaeger, Trent","Edwards, Antony","Zhang, Xiaolan"]
issued: "2004-05"
publisher: "ACM Transactions on Information and System Security"
link: "https://doi.org/10.1145/996943.996944"
doi: "10.1145/996943.996944"
original: "https://www.cs.ucr.edu/~trentj/papers/tissec2004.pdf"
accessed: "2026-10-20"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Linux authorization-hook placement and mediation coverage"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Consistency Analysis of Authorization Hook Placement in the Linux Security Modules Framework

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Consistency Analysis of Authorization Hook Placement in Linux Security Modules.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.cs.ucr.edu/~trentj/papers/tissec2004.pdf); this is a source reading, without experimental replication.

## Who is behind it

IBM/Symbian security researchers analyzing their own tools; informed mechanism evidence, not certification.

## Facts

- Runtime instrumentation samples one in twenty system calls to keep log growth below disk throughput. Exact excerpt: "we sample 1 out of 20 system calls" (section 4.1.7 Performance, printed p.190). As of 2004. Original methods. ^f1
- The static prototype collects only direct authorizations; its controlled-operation collection also omits reads. Exact excerpt: "only the direct authorizations are collected" (section 5.2, printed p.198). As of 2004. Original methods. ^f2

## Views

- The authors propose consistency analysis as assistance to manual verification of authorization requirements, with static analysis as an extension. ^v1

## Summary

The paper groups security-sensitive operations by contextual authorization behavior to identify missing or mismatched Linux Security Module hooks. Runtime analysis of Linux 2.4.16 uses deliberately sampled logs, so its instrumentation does not demonstrate lossless audit capture. Its static prototype also has narrower coverage: write accesses and direct authorizations are collected, while read accesses and inferred authorization relationships remain incomplete. Consistency identifies suspicious differences but does not independently determine every operation's correct required permission. The source therefore supports bounded mediation analysis and regression assistance. It supplies no demonstrated durable, fail-closed recording protocol. It expands the authors' 2002 Runtime Verification paper rather than providing independent replication.

## Methods and limits

Journal front matter and selected runtime methods, results, static extension and discussion passages.

Historical kernel, sampled dynamic coverage, incomplete static prototype, manual authorization-class checking; no tests reproduced.

## Import checks and corrections

- Extraction GCC-3.0.3 is GCC-3.0 followed by superscript footnote 3; retain GCC 3.0.
- Earlier 2002 Runtime Verification paper is an earlier version of this work.

**Full-text handling.** ACM notice says reuse beyond personal/classroom conditions requires prior specific permission and/or a fee; no open licence stated.

## Source and versions

- https://www.cs.ucr.edu/~trentj/papers/tissec2004.pdf

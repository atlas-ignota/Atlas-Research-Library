---
type: "source"
kind: "post"
title: "How to catch crypto miners using syscall signatures"
author: ["Belotti, Jonathon"]
issued: "2024-06-06"
publisher: "Modal"
link: "https://modal.com/blog/catching-cryptominers"
original: "https://modal.com/blog/catching-cryptominers"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How to catch crypto miners using syscall signatures

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-19/How to catch crypto miners using syscall signatures.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://modal.com/blog/catching-cryptominers); this is a source reading, without experimental replication.

## Who is behind it

Jonathon Belotti writes for Modal about the company's own runtime defenses. The provider has implementation knowledge and commercial incentives to demonstrate abuse control; no independent accuracy or shutdown-latency validation is supplied.

## Facts

- Modal says flagged containers are immediately terminated, separately from server-side decisions on automatically banning the associated user/workspace. Exact excerpt: "A flagged container is always immediately killed." (gVisor seccheck). As of 2024-06-06. Provider's first-party operational account, not independent verification. ^f1
- Modal reports zero false positives so far after starting with conservative rules, without giving denominator, period or ground-truth methodology. Exact excerpt: "so far there’s been zero false positives." (gVisor seccheck, final paragraph). As of 2024-06-06. Provider's first-party performance claim. ^f2

## Views

- Belotti expects incremental evolution of the runtime ruleset to keep pace with cryptomining abuse; proposed cross-syscall state, automatic blacklists and GPU-command rules are future options. ^v1

## Summary

Modal describes adding runtime syscall analysis to metadata-based cryptominer screening. Its default gVisor runtime provides events to a container-lifetime analyzer, which can flag suspicious execution patterns. Security events reach servers able to associate a container with its workspace and user. The article distinguishes the immediate killing of a flagged container from account-level banning decisions. It also reports zero false positives after conservative initial rules, but supplies no observation denominator, stated period, recall estimate or stopping-latency measurement. This is useful first-party evidence that a compute provider implements runtime enforcement, while its commercial incentives and absent independent validation limit assurance. Future GPU-command and richer stateful rules are proposals.

## Methods and limits

Article title/byline/date, technique discussion, gVisor seccheck, Next steps and footer; images/linked sources uninspected.

Provider self-report; no telemetry, implementation testing, linked-material review or independent enforcement verification. Does not test rogue AI detection or all Modal services.

## Import checks and corrections

- Keep container killing separate from account-banning decisions.
- No plain All rights reserved statement found; footer only © Modal 2026.

**Full-text handling.** Retained the freely published source under the library reproduction default; no restrictive notice was found in the checked edition.

## Source and versions

- https://modal.com/blog/catching-cryptominers

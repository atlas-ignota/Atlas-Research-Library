---
type: "source"
kind: "report"
title: "Breaking SGLang's Trust Boundaries"
author: ["Dayal, Apoorv"]
issued: "2026-07-30"
publisher: "Apoorv Dayal"
link: "https://thoughts.apoorvdayal.com/posts/sglang-disclosures/"
edition: "Author HTML displaying July 30, 2026; accessed October 15, 2026"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Breaking SGLang's Trust Boundaries

**Provenance.** Imported from Escher’s dot draft (SGLang - Tested Authorization Failures and Unverified Weight Capture.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://thoughts.apoorvdayal.com/posts/sglang-disclosures/); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Discoverer's controlled testing: direct implementation knowledge and reputational incentives, not independent reassessment.

## Facts

- SGLang 0.5.10.post1 tests disclosed administrative secrets to anonymous or ordinary inference clients: "admin key in plaintext" (Root Cause 1, credential-disclosure subsection). As of 2026-10-15; original source account/analysis. ^f1
- Distributed-management authorization was exercised; complete external weight capture and injection were not demonstrated: "Complete external NCCL capture; weight injection" (What I Actually Proved, CVE-2026-15978 row). As of 2026-10-15; original source account/analysis. ^f2
- Default "loopback binding" requires deployment changes for network exploitation (What ADMIN_OPTIONAL Means). As of 2026-10-15; original source account/analysis. ^f3

## Views

Dayal favors separating inference, administration and cluster membership, with independently enforced authorization (Fix the Class, Not Just the Payload). Tested boundary failures support this priority, but do not establish that proposed repairs suffice. ^v1

## Summary

A discoverer's evidence ledger separates reproduced authorization failures from source-confirmed weight-management paths. It provides a concrete boundary failure while explicitly limiting claims about complete model capture.

## Key numbers

Credential disclosure tested on SGLang 0.5.10.post1 (Root Cause 1; f1); complete external weight capture was not demonstrated (f2).

## Methods and limits

Combines controlled reproduction with code analysis. Parameter broadcasting is source-confirmed, not externally captured end-to-end. No frontier-lab breach, fleet prevalence, current exposure or SL3 certification follows; mitigation effectiveness was not measured.

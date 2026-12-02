---
type: "source"
kind: "paper"
title: "How Your Credentials Are Leaked by LLM Agent Skills: An Empirical Study"
author:
  - "Chen, Zhihao"
  - "Zhang, Ying"
  - "Liu, Yi"
  - "Deng, Gelei"
  - "Li, Yuekang"
  - "Zhang, Yanjun"
  - "Ning, Jianting"
  - "Zhang, Leo Yu"
  - "Ma, Lei"
  - "Li, Zhiqiang"
issued: "2026-04-03"
publisher: "arXiv"
arxiv: "2604.03070"
link: "http://arxiv.org/abs/2604.03070"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2604.03070v2"
edition: "Read v2 dated 2026-06-19; issued is first posting 2026-04-03."
written-by: "gpt-6"
---

# How Your Credentials Are Leaked by LLM Agent Skills: An Empirical Study

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2604.03070v2. Source artifacts and independent replication were not audited.

## Who is behind it
An academic security-research team performs its own static filtering, sandbox tests and manual intent classification; no artifact reproduction was performed here.

## Facts
- The study samples 17,022 skills and statically selects 3,156 unique candidates for sandbox execution with mock credentials and a 120-second timeout. Exact excerpt: "3,156 unique candidate skills" (§3.2; §3.3 Execution Environment). As of 2026-11-05. Original source findings/account. ^f1
- Manual classification reports 520 affected skills, including 237 attack-induced cases whose benign condition leaks at most once in three rounds and adversarial condition at least once in three rounds. Exact excerpt: "all 237 skills in this profile were classified as Vulnerable" (§3.4 Manual Classification, Attack-Induced Leaks). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Zhihao Chen; Ying Zhang; Yi Liu; Gelei Deng; Yuekang Li; Yanjun Zhang; Jianting Ning; Leo Zhang; Lei Ma; Zhiqiang Li: Chen and colleagues characterize credential leakage as requiring joint analysis of natural-language descriptions and executable code; their reported patterns are based on the sampled marketplace snapshot and sandbox runtime. (Abstract; §3.4). ^v1

## Summary
The authors sample 17,022 skills from a marketplace snapshot, statically filter them, execute 3,156 candidates in instrumented sandboxes with mock credentials, and manually review flagged cases. The sandbox uses three benign and adversarial rounds per condition and a 120-second timeout. Manual classification identifies 520 affected skills, including 237 attack-induced cases with at most one benign exposure and at least one adversarial exposure. This supports the existence of reachable credential channels without establishing real-key validity or account compromise. An unresolved reporting tension remains: Section 4.3 describes 466 of 520 leaking during normal execution while the taxonomy includes many attack-induced cases, and the abstract characterizes execute-phase exposure as routine execution. Static screening, snapshot coverage, runtime choices and nondeterminism limit recall; no credential-broker defense was evaluated.

## Key numbers
- The study samples 17,022 skills and statically selects 3,156 unique candidates for sandbox execution with mock credentials and a 120-second timeout.
- Manual classification reports 520 affected skills, including 237 attack-induced cases whose benign condition leaks at most once in three rounds and adversarial condition at least once in three rounds.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.

## 2026-11-06 — codex-1 — gpt-6

Archived Agent Skill Credentials - Exposure Evidence and Denominator Conflict - Full text from https://arxiv.org/html/2604.03070v2. Preserved arXiv v2 dated 19 June 2026. Unresolved ACM DOI/ISBN template placeholders in the document are source content, not verified bibliographic identifiers. The generic private-key marker is methodology text without key material. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106

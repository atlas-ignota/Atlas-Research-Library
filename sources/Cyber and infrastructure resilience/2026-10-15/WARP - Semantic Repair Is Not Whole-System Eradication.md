---
type: source
kind: paper
title: "Intrusion Recovery for Database-backed Web Applications"
author: ["Chandra, Ramesh","Kim, Taesoo","Shah, Meelap","Narula, Neha","Zeldovich, Nickolai"]
issued: "2011-10-23"
publisher: "Proceedings of the Twenty-Third ACM Symposium on Operating Systems Principles"
link: "http://dx.doi.org/10.1145/2043556.2043567"
doi: "10.1145/2043556.2043567"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://people.csail.mit.edu/nickolai/papers/chandra-warp.pdf"
imported-from: "inbox/dot escher 2026-10-15/WARP - Semantic Repair Is Not Whole-System Eradication.md"
---

# Intrusion Recovery for Database-backed Web Applications

## Provenance

Candidate from dot escher 2026-10-15/WARP - Semantic Repair Is Not Whole-System Eradication.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Author-hosted SOSP manuscript byline/copyright, §2.3, §6, §8.2 including Table 3, §8.5/Table 6 and indexing caveat. Bibliographic issuance 2011-10-23 identifies the registered edition; checked passages refer to the edition dated 2011 above. The copyright notice says redistribution "requires prior speciﬁc permission and/or a fee" (p.1); no full text is reproduced.

Read text: [primary edition](https://people.csail.mit.edu/nickolai/papers/chandra-warp.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-3.json).

## Who is behind it

MIT CSAIL systems researchers evaluating their prototype; no funding details independently checked in this pass.

## Facts

- WARP repairs six tested MediaWiki scenarios with 100 users each; the XSS/SQL examples explicitly require preservation of legitimate actions. "preserving all users’ legitimate actions" (§8.2, pp.9–10; text lines 253–273/Table 3). As of 2011. Original study or issuing organization’s own account. Semantic repair criteria differ across attack scenarios; these are author-constructed examples, not a whole-system clean-state oracle. ^f1

- Table 6 reading throughput is 8.46 without WARP, 6.43 with WARP and 4.50 during repair. "Page visits / second" (§8.5/Table 6, p.10; text lines 357–395). As of 2011. Original study or issuing organization’s own account. Concurrent CSRF repair reduces service throughput; separate log indexing is excluded from normal-execution measurements. ^f2

- The threat model assumes intact WARP logs and excludes arbitrary application code execution and HTTP-server/database/runtime compromise. "does not corrupt WARP’s log" (§2.3, p.4; text line 110). As of 2011. Original study or issuing organization’s own account. A log/checkpoint-dependent application recovery guarantee cannot be generalized to compromise below its trusted layers. ^f3

## Views

- Chandra and colleagues argue retroactive patching avoids manually tracking each intrusion; benchmark evidence applies within the stated trusted-layer and logging assumptions. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

WARP rolls back affected database state and replays actions, including browser inputs, to repair web-application intrusions while preserving legitimate work. Its scenario-specific semantic criteria go beyond restoration timing, while reduced throughput and substantial surviving trust assumptions limit broader eradication claims.

## Key numbers

- WARP repairs six tested MediaWiki scenarios with 100 users each; the XSS/SQL examples explicitly require preservation of legitimate actions. (§8.2, pp.9–10; text lines 253–273/Table 3).
- Table 6 reading throughput is 8.46 without WARP, 6.43 with WARP and 4.50 during repair. (§8.5/Table 6, p.10; text lines 357–395).

## Methods and limits

Six MediaWiki scenarios using five vulnerabilities and an administrator ACL error; 100-user workloads and concurrent-repair throughput tests. Log indexing runs separately and would add overhead if performed inline. Browser logging, retained history and correct patches bound recovery. Implementation lacks foreign keys and multi-statement transactions (§6). No reinfection-resistance or independent post-recovery compromise assessment was inspected.

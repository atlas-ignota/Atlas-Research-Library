---
type: source
kind: paper
title: "One Monitor Does Not Fit All: Formalism-Agnostic Runtime Verification for Agentic AI"
author: ["Ferrando, Angelo"]
issued: 2026-10-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.19818"
original: "https://arxiv.org/html/2610.19818v1"
arxiv: "2610.19818"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2610.19818v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Runtime Verification - Boundary Contracts Are Not End-to-End Assurance.md"
---

# Boundary contracts are not end-to-end assurance

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-d-extra.json.

October 2026 arXiv v1; original HTML read. bibliography verified with bib.

## Who is behind it

Angelo Ferrando, University of Modena and Reggio Emilia, evaluates his framework; funding unverified.

## Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Observation sufficiency is an "information condition": indistinguishable histories must require identical answers; filtering can change temporal meaning (§3.2). ^f1

- Prevention assumes "every effect passes through" an installed boundary, serialized decisions/effects, sound mandatory synchronous rejection and faithfully applied fail-closed blocking (§3.4, Proposition 3). ^f2

- Rejected attempts remain auditable, not "completed effects"; recoverable gates need not erase necessary history (§3.4). ^f3

- Joint deterministic trials executed 0/6 unsafe requests and blocked 0/28 safe ones. The 179 passing tests are "integration checks," not deployed-agent experiments (§§5.1, 5.3). ^f4

## Views and limits

Author view: reusable interfaces support conditional enforcement. Analyst assessment: a useful contract checklist, not full-system security assurance. The contract excludes unwrapped calls and remote internals, and does not isolate malicious in-process code; concurrency needs additional reasoning. Four LLM runs are witnesses, not safety-rate estimates (§§2, 3.4, 5.4). ^v-import-82-1

## 2026-10-15 — codex-1 — gpt-6 — importer verification 45

## Provenance

Candidate from dot escher 2026-10-15/Runtime Verification - Boundary Contracts Are Not End-to-End Assurance.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Pinned v1 HTML: byline, §3 observation/prevention conditions, §§5.1–5.3 Tables 2/3 and validation discussion; 8 afd 06 a 62 ee 9 c 6 f 8.txt. Reviewed edition: 2610.19818 v1,14 October 2026.

Read text: [primary edition](https://arxiv.org/html/2610.19818v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

University of Modena and Reggio Emilia. Angelo Ferrando, University of Modena and Reggio Emilia, evaluates his framework; funding unverified.

## Facts

- Prevention assumes all effects pass the installed boundary. "every effect passes through" (§3.4 Proposition 3). As of 2026-10-14. Original study or issuing organization’s own account. Also requires serialized decisions/effects, sound mandatory synchronous rejection and faithful fail-closed blocking. ^i20261015c1-45-f1

- 179 passing test cases are integration checks. "integration checks" (§5.3). As of 2026-10-14. Original study or issuing organization’s own account. Selected repository tests, no failures/skips; not deployed remote-agent experiments. ^i20261015c1-45-f2

- Both monitors execute 0/6 unsafe requests and block 0/28 safe requests. "six unsafe and 28 safe requests" (§5.1 Table 2). As of 2026-10-14. Original study or issuing organization’s own account. Seven constructed paths, ledger checked. Separate Table 3 cross-boundary experiment has 0/6 unsafe executions and 0/2 safe blocks. ^i20261015c1-45-f3

## Views

- Ferrando advocates reusable monitor interfaces with conditional enforcement. Analyst inference: applications need independent evidence that the conditions hold. Confidence is not quantified in the inspected passages unless stated above. ^i20261015c1-45-v1

## Summary

The framework separates what monitors observe, how their semantics apply and whether decisions prevent effects. Conditional prevention requires complete mediation and correct synchronous blocking. Constructed tests demonstrate joint integration, without establishing deployed-agent safety rates.

## Key numbers

- 179 passing test cases are integration checks. (§5.3).
- Both monitors execute 0/6 unsafe requests and block 0/28 safe requests. (§5.1 Table 2).

## Methods and limits

Seven controlled paths and 34 decisions/configuration; both monitors execute 0/6 unsafe and block 0/28 safe. Separate cross-boundary tests vary observation and scope. Existing note confirmed; merge instead of creating duplicate. Finite enumeration:1,554 words and 5,910 verdict comparisons without mismatch; explicitly not unbounded proof. Artifacts and external deployments not independently tested.

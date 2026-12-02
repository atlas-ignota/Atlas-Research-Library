---
type: "source"
kind: "paper"
title: "Ariadne: A Minimal Approach to State Continuity"
author: ["Strackx, Raoul","Piessens, Frank"]
issued: 2016-08
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/strackx"
original: "https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_strackx.pdf"
venue: "25th USENIX Security Symposium"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Ariadne: A Minimal Approach to State Continuity

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_strackx.pdf.

## Who is behind it
KU Leuven/iMinds researchers; prototype self-evaluation; funding unverified.

## Facts

- Recovery needs two increments, with new packages durably written before corresponding increments; one increment does not prevent stale packages. Exact wording: "increment the monotonic counter twice" (§ 4.1, pp.879–880). As of 2016 paper; Original source’s study, design or operational account; not independently replicated. ^f1
- Nondeterministic sources count as input and must be stored before use, as required by Requirement 1. Exact wording: "Only Deterministic Protected Modules" (§ 3.2, p.877, Requirement 2). As of 2016 paper; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors claim one-bit update minimality; theoretical argument, not measured crash-recovery assurance (§ 4.2). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Ariadne addresses rollback of protected persistent state when untrusted storage can be restored to an older version. It combines protected execution with a monotonic counter and a specified persistence and recovery sequence. The checked requirements show that a counter alone is insufficient: the order in which state is made durable and the counter is advanced matters. The construction also assumes deterministic protected execution, with inputs persisted at the required point. Its safety argument and prototype concern a restricted trusted computing base. Storage deletion and denial of service can still prevent progress. The imported reading does not establish a crash-injection validation campaign or physical security of every counter implementation. Performance figures in the draft are therefore secondary to the checked protocol obligations.

## Key numbers

- Recovery requires two counter increments in the specified sequence (§ 4.1, pp.879–880). Prototype latency measurements are not used as a crash-recovery guarantee.

## Methods and limits
Trusted isolation, code, counter and cryptography; singleton enforcement required. Malicious deletion/DoS can prevent recovery; ME physical/replay security uncertain (§§ 2,6). Artifacts unvalidated; no crash-injection benchmark identified.

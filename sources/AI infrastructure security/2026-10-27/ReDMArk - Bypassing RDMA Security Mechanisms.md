---
type: "source"
kind: "paper"
title: "ReDMArk: Bypassing RDMA Security Mechanisms"
author: ["Rothenberger, Benjamin","Taranov, Konstantin","Perrig, Adrian","Hoefler, Torsten"]
issued: 2021-08
publisher: "USENIX Association; 30th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity21/presentation/rothenberger"
original: "https://www.usenix.org/system/files/sec21-rothenberger.pdf"
accessed: 2026-10-27
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "escher dot; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ReDMArk: Bypassing RDMA Security Mechanisms

## Provenance
Imported the Escher draft; original USENIX proceedings threat-model and disclosure passages checked using per-page extraction. Physical PDF p. 2 is printed p. 4277.

## Who is behind it
ETH Zurich researchers study RDMA security mechanisms. This is original security analysis; the imported facts describe threat assumptions and disclosure, not present vendor assurance.

## Facts

- Four threat placements share the "same network": a legitimate off-path client, root-controlled host, on-path adversary and manipulated victim code (section 3, printed p. 4279; PDF p. 4). Original 2021 model definitions; these are distinct access prerequisites. ^f1

- Mellanox, Broadcom and Microsoft were notified "prior to the submission" (Responsible Disclosure, printed p. 4290; PDF p. 15). Original authors' disclosure statement, published 2021; not a fix-release or completed-rollout date. ^f2

## Views

- The authors recommend header authentication, payload encryption and changes to memory-window/protection mechanisms (conclusion). This reading does not establish completed implementation or successful retests. ^v1

## Summary
ReDMArk examines RDMA protection, authentication and resource-management mechanisms under four attacker placements. Those placements should remain distinct: legitimate connection access, root privileges, traffic interception and changed victim code give an adversary different opportunities. The source is useful for comparing a proposed defense's trusted components and network assumptions with the attacks it is meant to stop. The sampled disclosure statement establishes that three suppliers were informed before submission. It supplies neither an exact notification date nor evidence of a patched installed fleet. Those endpoints require separate vendor records or operator tests. The original draft also summarized the hardware/setup table; this import does not repeat its complete device matrix because the aligned table cells were not independently checked. The note therefore preserves the verified threat taxonomy and disclosure evidence without converting the study into a claim about all current RDMA-capable AI infrastructure.

## Methods and reading limits
Cover, threat model, setup/conclusion/disclosure and acknowledgments sampled. Table 1, full attack evaluations, source code and present remediation were not independently audited.

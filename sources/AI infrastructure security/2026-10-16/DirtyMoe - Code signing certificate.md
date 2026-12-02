---
type: "source"
kind: "post"
title: "DirtyMoe: Code signing certificate"
author: ["Chlumecký, Martin"]
issued: 2021-09-17
publisher: "Avast Threat Labs; Gen Digital hosting"
link: "https://www.gendigital.com/blog/insights/research/dirtymoe-code-signing-certificate"
original: "https://www.gendigital.com/blog/insights/research/dirtymoe-code-signing-certificate"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# DirtyMoe: Code signing certificate

## Provenance
Original post imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.gendigital.com/blog/insights/research/dirtymoe-code-signing-certificate.

## Who is behind it
Avast threat-researcher report, not an independent fleet audit.

## Facts

- Author says stale CryptnetUrlCache makes UAC classify tested revoked-signature malware as unknown publisher rather than block it. Exact wording: "unknown publisher" (§ 3.2 CRL Verification by UAC). As of 2021-09-17 article; Original source’s study, design or operational account; not independently replicated. ^f1
- After manually adding appropriate CRL to Certificate Storage, tested UAC blocks the application without Cryptographic Services assistance. Exact wording: "therefore offline" (§ 3.2). As of 2021-09-17 article; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Chlumecký hypothesizes boot-performance considerations explain omitted kernel CRL checks; he explicitly calls for further research (§ 5). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Chlumecky's vendor investigation follows code-signing distrust through concrete Windows verification paths. The checked UAC experiment shows that the presence of a revoked certificate and delivery of the relevant revocation information are separate conditions. A stale local state can produce a different result from a manually updated one. The broader draft also distinguishes executable admission from driver behavior. These historical experiments help explain why issuer-side revocation alone is insufficient evidence of receiving-system enforcement. They do not establish a current Windows prevalence estimate, fleet-wide propagation time or a model-loader guarantee. The author's explanation of a kernel-performance rationale remains a hypothesis, rather than an experimentally established reason for the observed behavior.

## Key numbers

- No repeated-trial count or revocation-propagation distribution is supplied by the checked historical UAC experiment (§ 3.2). The before/after CRL state is its comparison boundary.

## Methods and limits
Historical vendor experiment. No replication denominator, revocation-to-enforcement latency or Secure Boot/HVCI configuration reported; telemetry detections are not confirmed successful loads. No present-Windows or model-loader conclusion follows.

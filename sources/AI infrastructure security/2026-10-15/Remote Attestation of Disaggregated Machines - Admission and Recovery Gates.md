---
type: "source"
kind: "report"
title: "Remote attestation of disaggregated machines"
author: ["Google Cloud"]
publisher: "Google Cloud"
link: "https://docs.cloud.google.com/docs/security/remote-attestation"
accessed: "2026-10-15"
license: "CC BY 4.0, except otherwise noted; code samples Apache 2.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
edition: "Public security whitepaper; substantive status explicitly updated May 2024; original publication date unspecified"
reviewed-url: "https://docs.cloud.google.com/docs/security/remote-attestation"
---

# Remote attestation of disaggregated machines

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Public text read; May 2024 snapshot, not a 2026 assessment.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://docs.cloud.google.com/docs/security/remote-attestation>).

## Who is behind it
Google describes its infrastructure and markets cloud services; no independent assessment.

## Facts
- The scheduler "only issues jobs" and user data after measurements match the machine-specific policy; successful attestation grants short-lived task credentials (Remote attestation operations; Successful attestation). As of 2026-10-15 reading; original source account. ^c2i1209-42-f1
- The BMC is "unprivileged" for attestation: it transports signed measurements, while the verifier checks nonce freshness and hardware/firmware identities against policy (Obtaining/Evaluating attested measurements). As of 2026-10-15 reading; original source account. ^c2i1209-42-f2
- Revocation lists are "pushed asynchronously" and checked locally to avoid online service dependencies; no propagation bound is stated (Policy revocation). As of 2026-10-15 reading; original source account. ^c2i1209-42-f3
- Failed machines are excluded from customer jobs; automated reimaging is attempted. Exclusion persists until re-attestation succeeds. Rollouts with increasing failures are "stopped automatically" (Failed attestation). As of 2026-10-15 reading; original source account. ^c2i1209-42-f4

## Methods and limits
Operator account, not an experiment, fleet compliance census or runtime-behavior guarantee. Trust remains in measurement roots, policy generation and build integrity.

## Views
Google prioritizes availability through local verification. This describes an engineering tradeoff, not measured emergency-revocation latency. ^c2i1209-42-v1

## Summary

Google describes an attestation system that turns hardware and firmware measurements into scheduling and recovery gates. A verifier checks signed measurements against per-machine policies; successful challenges unlock short-lived credentials, while failures trigger exclusion, repair and potentially halted rollouts. Locally stored revocation lists protect availability through asynchronous distribution. This is a useful operator description of enforcement architecture, but its May 2024 status statement and lack of measured emergency propagation latency limit current reliability claims.

## Key numbers

- Substantive status as of May 2024 (page introduction).
- No numeric CRL propagation bound or credential lifetime in the inspected page.

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Remote attestation operations; Successful attestation and Obtaining attested measurements; Evaluating attested measurements. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.


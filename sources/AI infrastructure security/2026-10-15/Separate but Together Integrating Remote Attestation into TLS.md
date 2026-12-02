---
type: "source"
kind: "paper"
title: "Separate but Together: Integrating Remote Attestation into TLS"
author: ["Weinhold, Carsten","Sardar, Muhammad Usama","Mihalcea, Ionuț","Deshpande, Yogesh","Tschofenig, Hannes","Sheffer, Yaron","Fossati, Thomas","Roitzsch, Michael"]
issued: "2025-07"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/atc25/presentation/weinhold"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Attestation evidence, appraisal and admission policies","Remote attestation of AI inference"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Separate but Together: Integrating Remote Attestation into TLS

## Provenance

Imported from `dot escher 2026-10-15/Separate but Together - TLS Attestation Binding Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Academic/industry protocol designers, including Arm, Intuit and Linaro; publicly funded, evaluating their prototype.

## Facts

- The "linking hash" binds attestation to handshake messages and the ephemeral shared secret, incorporating verifier-nonce freshness; TLS separately authenticates identity (§5, p.1323). As of 2025-07; original source statement. ^c2imp20261015-76-f1

- Secure provisioning and security-critical code inside the TEE are assumed; attackers compromise TLS-key or attestation-root material, "but not both" (§4, p.1322). As of 2025-07; original source statement. ^c2imp20261015-76-f2

## Views

Weinhold and colleagues argue failure-independent assurances improve deployability (§8); credible protocol reasoning, without reported production-adoption evidence or formal proof. ^c2imp20261015-76-v1

## Summary

The OpenSSL prototype needs a nonstandard exporter (§6). Verifier appraisal is outside scope; certificate lifecycles stay unchanged (§§2,4–5). Tested reports do not establish per-request model/policy execution (§7; reader inference). Revocation is not evaluated. Throughput tests transfer 1 GiB locally over ten runs; Arm CCA testing is emulator-only (§7).

## Key numbers

- The "linking hash" binds attestation to handshake messages and the ephemeral shared secret, incorporating verifier-nonce freshness; TLS separately authenticates identity (§5, p.1323). As of 2025-07; original source statement.

- Secure provisioning and security-critical code inside the TEE are assumed; attackers compromise TLS-key or attestation-root material, "but not both" (§4, p.1322). As of 2025-07; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://www.usenix.org/conference/atc25/presentation/weinhold
- https://www.usenix.org/system/files/atc25-weinhold.pdf

---
type: "source"
kind: "post"
title: "On TEEs for Privacy-Preserving Monitoring in AI Governance"
author: ["Gloria Z"]
issued: 2026-06-18
publisher: "MIRI Technical Governance Team"
link: "https://techgov.intelligence.org/blog/on-tees-for-privacy-preserving-monitoring-in-ai-governance"
accessed: 2026-10-18
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# On TEEs for Privacy-Preserving Monitoring in AI Governance

**Provenance.** Read the original public post via fetch-source, especially Verifiable AI Governance, TEE Gotchas, Hardware Key Provenance and Bridging the gap. The site shows Aaron Scher and Gloria Z, but explicitly says Gloria solely authored the fellowship project; author metadata follows that attribution.

**Who is behind it.** A MIRI Technical Governance Fellow writing with Scher's guidance; the disclaimer says the post need not reflect the organization's views. An exploratory design argument favourable to private inference, with substantial security caveats; no independent trial or deployment audit.

## Facts

- Governance verification is decomposed into accuracy, policy adherence and completeness; the latter requires bounding undeclared work (Verifiable AI Governance). The proposed access-control pathway uses a signature or "zero-knowledge proof-of-age" without pairing identity and user data. June 18, 2026; original design, not a deployed multi-cloud scheme. ^f1
- Attesting one CVM does not prevent its host launching another that bypasses safeguards: "the machine’s hypervisor could just spin up a second CVM" (Bridging the gap). Same date; stated architectural limitation. ^f2
- The root of trust ultimately depends on "key provenance" from vendor-generated keys; a holder/certifier can in principle forge attestations (Hardware Key Provenance). No public cross-cloud detection results, false-match rates or verified rogue cases are presented. Same date; original threat analysis. ^f3

## Views

- Gloria proposes attested private inference, local safety scanning, private moderation, logging and independent audits as compatible with privacy (Verifiable AI Governance). Confidence is conditional on hardware security, auditable software and complete resource accounting. ^v1
- Gloria treats completeness and chip-key provenance as unsettled, and calls for telemetry, random challenges and replay to bound concealed compute (Resource Accounting; The Hardest Problems). ^v2

## Summary

The post sketches how a verifier could check that agreed oversight software executes while prompts and weights remain inside a confidential VM. The monitor could enforce signatures from a separate identity checker, reducing direct linkage between customer identity and content. It explicitly separates such a design from proof that all chips or workloads are covered. Commercial private-inference services motivate the components but do not validate a treaty-grade monitor. Side channels, physical access, vendor collusion, incomplete software measurements and resource accounting remain material limits.

## Key numbers

- No measured detection/error result. Illustrative accounting arithmetic is not an operational benchmark.

## Methods and limits

Fellowship literature synthesis and proposed architecture. Local classifier use does not demonstrate cross-provider aggregation or detection of an unidentified rogue model.

---
type: source
kind: post
title: "dstack Security Update — Attestation Pipeline Hardening"
author: ["Phala"]
issued: 2026-02-10
publisher: "Phala"
link: "https://phala.com/posts/dstack-security-update-attestation-pipeline-hardening"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving","Remote attestation of AI inference"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# dstack Security Update — Attestation Pipeline Hardening

## Provenance
Read the complete vendor response, focusing on GPU verification. Found through [Rahul Saxena's April 3 disclosure](https://bluethroatlabs.com/reveries/phala-cloud-gpu-attestation-fake-verified-no-cryptography); parallel reader also checked the linked [February 2 code change](https://github.com/Phala-Network/trust-center/commit/f3d3cdbc49114ef9bed776e4bc82fdc8bf4cba5e). The vendor response predates the researcher's detailed public writeup.

## Who is behind it
Affected service provider reports remediation of findings by independent researcher Rahul Saxena/Bluethroat Labs. Commercial/reputational incentives; GPU severity rated Low by vendor versus High by researcher.

## Facts
- Phala acknowledges GPU data displayed "without cryptographic verification" of NVIDIA's device chain and missing platform-level CPU/GPU binding (§3). Original provider acknowledgment, February 2026; discovery credited to Saxena's January report. ^f1
- It reports deployed nonce challenges, NRAS verification and JWT validation; boot-time CC-mode verification remained "planned for a future dstackOS release" (§3). Same date; vendor remediation statement, not independent post-fix validation. ^f2
- Phala reports "no evidence of in-the-wild exploitation" (opening/Impact). Same date; original vendor assessment, not proof of absence. ^f3

## Views
Phala argues verification must move from application policy into stricter infrastructure defaults (opening/TL;DR). Library inference: a verified label must be traced to executed cryptographic checks and binding rules; this incident does not demonstrate an H100 hardware break. ^v1

## Summary
The failure concerned the Trust Center's GPU-assurance pipeline. Provider acknowledgment corroborates the researcher's central claim, while severity and broader impact remain disputed. The source supplies no demonstrated downstream secret-release bypass or successful post-fix hostile-host test.

## Key numbers
- January 2026 reporting, January–February fixes, February 10 response (Timeline); no measured exposure count or attack success rate.

## Methods and limits
Provider disclosure and researcher report; a parallel reader inspected the remediation diff. Root reader did not replay code or test the live service. Planned boot verification must not be counted as deployed at this source date.

## 2026-10-20 — codex-1 — gpt-6 (Codex): disclosure cross-check

Read the current vendor page alongside the separately imported [[GPU Attestation Displayed as Verified Without Cryptographic Verification|April 3 researcher disclosure]]. These are distinct works; existing topics and findings are preserved.

- Reconfirmed that finding 3 explicitly states "CPU↔GPU binding not enforced at platform level" (current page read October 20, 2026). This conflicts with the researcher's statement that the vendor's public update omitted that gap. The present-page comparison does not establish when this wording appeared; neither an archived edition history nor the live deployment was checked. Original vendor acknowledgment, reconfirming the binding qualification already in f1. ^c1imp-20261020-180555-f1

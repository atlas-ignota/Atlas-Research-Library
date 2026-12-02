---
type: "source"
kind: "paper"
title: "Understanding the Status and Strategies of the Code Signing Abuse Ecosystem"
author: ["Zhao, Hanqing","Zhang, Yiming","Ying, Lingyun","Zhang, Mingming","Liu, Baojun","Duan, Haixin","You, Zi-Quan","Zhang, Shuhao"]
issued: 2026
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "https://doi.org/10.14722/ndss.2026.242857"
doi: "10.14722/ndss.2026.242857"
original: "https://www.ndss-symposium.org/wp-content/uploads/2026-f2857-paper.pdf"
venue: "Network and Distributed System Security (NDSS) Symposium 2026"
accessed: 2026-10-16
license: "NDSS 2026: noncommercial reproduction permitted with Internet Society notice and citation"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Understanding the Status and Strategies of the Code Signing Abuse Ecosystem

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.ndss-symposium.org/wp-content/uploads/2026-f2857-paper.pdf.

## Who is behind it
Tsinghua, QI-ANXIN and Zhongguancun security researchers use partner-company telemetry: specialist access, selected coverage.

## Facts

- Among 11, 797 certificates abused to sign malware in public-CA dataset, 2072 revoked as of writing. Exact wording: "2,072 (17.56%)" (§IV-C, p.9). As of study writing, published 2026 with datasets ending 2024; original measurement ^f1
- Of 228, 206 public-CA signed malware samples,91, 346 passed SignTool including revocation at study time. Exact wording: "including revocation" (§IV-C, p.9). As of study writing, published 2026 with datasets ending 2024; original measurement ^f2

## Views

- Authors recommend transparent issuance/revocation and verifier redesign; observational failures motivate, but do not validate, these remedies (§VII-B). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The study examines abuse of code-signing certificates using malware samples, certificate information and partner telemetry. It distinguishes issuer-side revocation status from the outcome of a receiving verifier that includes revocation checking. Those denominators describe different populations: certificates and signed binaries should not be interchanged. The broader analysis also classifies potentially problematic certificates using issuer and service metadata, which is different from individually demonstrating enforcement failure. Coverage, antivirus-derived labels, missing revocation information and historical sample dates limit prevalence claims. The findings motivate investigating verifier behavior but do not validate proposed redesigns or establish what any model-signing system would do. Neither admission denial nor certificate revocation demonstrates termination of already-running code.

## Key numbers

- 2,072/11,797 malware-signing certificates revoked (17.56%);91,346/228,206 signed binaries still pass SignTool including revocation (§IV-C, p.9). Certificates and binaries are separate denominators.

## Methods and limits
VirusShare/vendor samples through 2024; antivirus-derived labels, incomplete CRLs and identity-classification assumptions. Ghost classification concerns expired/revoked issuers or discontinued services. Windows build and SignTool version are not established in inspected sections; figures not visually verified (§§III, IV-D; Appendices B–D).

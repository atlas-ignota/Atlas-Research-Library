---
type: topic
title: "Client-side content scanning and safeguards"
areas: ["AI infrastructure security"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Client-side content scanning and safeguards

**Scope.** Proposed client-side image scanning, hash robustness, privacy/escalation safeguards, service conditions and withdrawal decisions. [[Cross-platform abuse-signal sharing and safeguards]] covers GIFCT/Lantern sharing; [[AI-generated abuse imagery and model provenance]] covers generative-abuse evidence.

**Read this first.** This topic organizes the library source notes and preserves their edition, reading and attribution limits. Original publications were not newly rechecked in this organizing pass.

## Overview

- **Hash attacks test a component.** Struppek and colleagues demonstrate NeuralHash collisions and evasion on surrogate datasets while Apple’s system was not in production; their endpoint does not traverse the complete reporting pipeline. [Struppek et al. 2022 f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/Learning%20to%20Break%20Deep%20Perceptual%20Hashing%20-%20NeuralHash.md)
- **Architecture, deployment and access rules differ.** Apple’s threat review, later withdrawal account and PhotoDNA FAQ describe different products and stages; none supplies a common field wrongful-report rate. [Apple threat review f1](../sources/AI%20infrastructure%20security/2026-10-18/Apple%20CSAM%20Detection%20-%20Security%20Threat%20Model%202021.md) [Apple response f1](../sources/AI%20infrastructure%20security/2026-10-18/Apple%20response%20to%20HEAT%20Initiative%20-%20abandoning%20CSAM%20scanning.md) [PhotoDNA FAQ f1](../sources/AI%20infrastructure%20security/2026-10-18/PhotoDNA%20FAQ%20-%20Data%20flow%20and%20reporting%20boundaries.md)
- **Privacy/security critiques preserve their tested design.** The client-side scanning critique addresses proposed scanning risks, without evaluating confidential AI-serving security. [Client-side scanning critique f1](../sources/AI%20infrastructure%20security/2026-10-18/Bugs%20in%20our%20pockets%20-%20Risks%20of%20client-side%20scanning.md)

## Facts

### Proposed architecture, safeguards and withdrawal

- Apple's August 2023 letter confirms it abandoned the proposed hybrid iCloud Photos CSAM-matching system after consultations raised security/privacy concerns. It distinguishes Communication Safety, available since December 2021, whose on-device nudity processing does not send content to Apple; the continuing feature does not establish deployment of the abandoned matching/reporting pipeline. [Neuenschwander 2023 f1, f2, v1](../sources/AI%20infrastructure%20security/2026-10-18/Apple%20response%20to%20HEAT%20Initiative%20-%20abandoning%20CSAM%20scanning.md)

- Apple's August 2021 proposal requires hash submissions from two organizations in separate jurisdictions, an account threshold and a second hash plus human confirmation before reporting. Its own 100-million-non-CSAM-image test yielded three human-confirmed false positives; the initial thirty-image threshold and below-one-in-a-trillion account-flagging target are design assumptions/claims, not live production error rates. [Apple 2021 f1–f4](../sources/AI%20infrastructure%20security/2026-10-18/Apple%20CSAM%20Detection%20-%20Security%20Threat%20Model%202021.md)

### Hash robustness and reporting pipelines

- Microsoft's PhotoDNA FAQ distinguishes on-premise matching from its vetted hosted REST service, where customer images reach Microsoft before hashing despite a stated no-storage policy. It permits auditing and aggregate NCMEC match reports while leaving customer reporting obligations in place; hosted access differs from local-only computation. [Microsoft accessed 2026 f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/PhotoDNA%20FAQ%20-%20Data%20flow%20and%20reporting%20boundaries.md)

- Struppek and colleagues forced NeuralHash collisions in about 90% of 10,000 selected ImageNet images using a surrogate hash database. Apple’s system was not in production, and the component attack did not pass its second-hash, multi-match and human-review reporting pipeline; no innocent-account report rate was measured. [Struppek et al. 2022 f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/Learning%20to%20Break%20Deep%20Perceptual%20Hashing%20-%20NeuralHash.md)

## Views

- Abelson and colleagues argue that client-side scanning and secret target lists enable expansion toward lawful/political content and create accountability tensions. Cross-jurisdiction corroboration, human review and thresholds depend on institutional independence and resistance to pressure; this is an architectural/policy critique of Apple's proposal rather than a demonstrated PSI break or production abuse rate. [Abelson et al. 2024 f1, v1–v3](../sources/AI%20infrastructure%20security/2026-10-18/Bugs%20in%20our%20pockets%20-%20Risks%20of%20client-side%20scanning.md)

## Contradictions

## Key numbers

## Open questions

## Gaps

These records do not provide a production end-to-end false-report denominator for Apple’s withdrawn proposal. A component collision or ordinary match error is distinct from a final human/escalation decision.

## Sources
- [Bugs in our pockets: the risks of client-side scanning](../sources/AI%20infrastructure%20security/2026-10-18/Bugs%20in%20our%20pockets%20-%20Risks%20of%20client-side%20scanning.md) · tier 1 · paper · 2024

- [Security Threat Model Review of Apple’s Child Safety Features](../sources/AI%20infrastructure%20security/2026-10-18/Apple%20CSAM%20Detection%20-%20Security%20Threat%20Model%202021.md) · tier 2 · report · 2021
- [Apple response to Sarah Gardner, HEAT Initiative](../sources/AI%20infrastructure%20security/2026-10-18/Apple%20response%20to%20HEAT%20Initiative%20-%20abandoning%20CSAM%20scanning.md) · tier 2 · article · 2023
- [Learning to Break Deep Perceptual Hashing: The Use Case NeuralHash](../sources/AI%20infrastructure%20security/2026-10-18/Learning%20to%20Break%20Deep%20Perceptual%20Hashing%20-%20NeuralHash.md) · tier 2 · paper · 2022
- [PhotoDNA FAQ](../sources/AI%20infrastructure%20security/2026-10-18/PhotoDNA%20FAQ%20-%20Data%20flow%20and%20reporting%20boundaries.md) · tier 2 · webpage
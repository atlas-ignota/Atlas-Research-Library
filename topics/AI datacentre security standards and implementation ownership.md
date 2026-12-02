---
type: topic
title: "AI datacentre security standards and implementation ownership"
areas: ["AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI datacentre security standards and implementation ownership

**Scope.** Public proposals, stakeholder comments, workshops and departmental commitments on AI datacentre standards, including responsibility allocation and the physical/supply-chain scope. [[Model-weight and datacentre security engineering]] covers the joined technical architecture; [[Delivery and accreditation of secure AI infrastructure]] covers delivered/accredited facilities.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **IAPS proposes staged standards beyond weight theft.** Its twenty-one-expert report recommends baseline, OC4 and OC5 stages spanning facilities, supply chain and personnel; the proposed institutional allocation is not an adopted lead-office assignment ([Grunewald and Brass Gershovich f1-f2, v1-v4](../sources/AI%20infrastructure%20security/2026-10-19/Accelerating%20AI%20Data%20Center%20Security%20-%20IAPS%202025.md)).

- **Public 2026 records identify participants and commitments without resolving all ownership.** The departmental strategy promises interagency technical standards; NIST's workshop names ITL/CAISI and HPCMP organizers and facilities/supply-chain chairs ([Department f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/DoW%20AI%20Strategy%20January%202026%20-%20Secure%20datacenter%20standards%20task.md), [NIST f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/NIST%20July%202026%20AI%20data%20center%20security%20workshop%20and%20agenda.md)).

- **Comments ask for more explicit responsibility and recovery boundaries.** ACT proposes operator/model-owner/tenant allocation; Adwant's local examples test authorization and logging concepts while excluding accelerator isolation, attestation and physical attacks ([ACT f1-f2, v1-v4](../sources/AI%20infrastructure%20security/2026-10-19/ACT%20comments%20on%20NIST%20SP%20800-239%20-%20September%202026.md), [Adwant f1-f4, v1-v3](../sources/AI%20infrastructure%20security/2026-10-19/Adwant%20comments%20on%20NIST%20SP%20800-239%20-%20Public%20reproduction%20packet.md)).

## Facts

### Consultation and test scope

- NIST's AI SP 800-53 overlay concept assumes existing enterprise access, account, authentication, configuration and incident-response controls. Its planned use-case-at-a-time development and early-FY26 public-draft goal describe a program proposal, without establishing delivery, enterprise completeness or effectiveness. [NIST overlay concept f1-f2](../sources/AI%20security%20and%20control/2026-10-20/SP%20800-53%20Control%20Overlays%20for%20Securing%20AI%20Systems%20Concept%20Paper.md)

- Adwant's public packet reports September 12, 2026 submission and forty-eight passing unit-test methods on synthetic/local state. It expressly excludes real accelerator isolation, attestation, DMA, revocation and physical attacks; the appendix is not a datacentre security validation ([Adwant f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Adwant%20comments%20on%20NIST%20SP%20800-239%20-%20Public%20reproduction%20packet.md)).

### Agency commitments and authority

- ERDC's August 2026 note reviews DoD facilities policy and repeats Army CIO/G-6 construction/leasing authority under a 2019 regulation. It identifies neither a new AI-security standard owner nor an approved high-security facility ([Burkett et al. 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/DoD%20data%20center%20policy%20and%20next%20steps%20-%20ERDC%202026.md)).
- The January 9, 2026 departmental AI strategy promises interagency technical standards for new secure datacentres and support for the Genesis-linked platform. It supplies no lead office, deliverable, completion date or facility approval ([Department of War 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/DoW%20AI%20Strategy%20January%202026%20-%20Secure%20datacenter%20standards%20task.md)).
- NIST's July 2026 workshop lists ITL/CAISI and DoW HPCMP organizers, named facilities and supply-chain chairs and a CAISI framework presentation. The agenda establishes consultation roles, without assigning the draft's entire correlative initiative or publishing an adoption result ([NIST 2026 f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/NIST%20July%202026%20AI%20data%20center%20security%20workshop%20and%20agenda.md)).

## Views

- Grunewald and Brass Gershovich's IAPS report draws on twenty-one experts and proposes staged security standards, government R&D and information sharing. Its proposed scope includes construction, manufacture, physical security, incident reporting and personnel; it does not identify the owner of a later correlative initiative ([IAPS 2025 f1-f2, v1-v4](../sources/AI%20infrastructure%20security/2026-10-19/Accelerating%20AI%20Data%20Center%20Security%20-%20IAPS%202025.md)).
- ACT's September 2026 NIST comments ask recommendations to name the responsible operator, model owner or tenant, favor metadata-first logging and risk-scaled supplier assurance, and flag the draft's excluded supply-chain domain. Submission is author-reported; no NIST disposition is retained ([ACT 2026 f1-f2, v1-v4](../sources/AI%20infrastructure%20security/2026-10-19/ACT%20comments%20on%20NIST%20SP%20800-239%20-%20September%202026.md)).

## Contradictions

The source populations and endpoints differ; no pooled result is inferred.

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

## Gaps

No complete adopted facilities/supply-chain standard, authoritative assignment of the correlative initiative, acceptance of the submitted comments or accredited facility outcome is established by these readings.

## Sources

- [Comments of ACT on AI Data Center Security Analysis: A High-Performance Computing (HPC) Driven Approach, NIST SP 800-239 ipd](../sources/AI%20infrastructure%20security/2026-10-19/ACT%20comments%20on%20NIST%20SP%20800-239%20-%20September%202026.md) · tier 1 · report · 2026
- [Securing AI Data Center: Architecture, Security Posture, and Emerging Standards](../sources/AI%20infrastructure%20security/2026-10-19/NIST%20July%202026%20AI%20data%20center%20security%20workshop%20and%20agenda.md) · tier 1 · webpage · 2026

- [Accelerating AI Data Center Security](../sources/AI%20infrastructure%20security/2026-10-19/Accelerating%20AI%20Data%20Center%20Security%20-%20IAPS%202025.md) · tier 2 · report · 2025
- [Comments on NIST SP 800-239 Initial Public Draft](../sources/AI%20infrastructure%20security/2026-10-19/Adwant%20comments%20on%20NIST%20SP%20800-239%20-%20Public%20reproduction%20packet.md) · tier 2 · report
- [Data center policy, requirements, and next steps in the Department of Defense](../sources/AI%20infrastructure%20security/2026-10-19/DoD%20data%20center%20policy%20and%20next%20steps%20-%20ERDC%202026.md) · tier 3 · report · 2026
- [Artificial Intelligence Strategy for the Department of War](../sources/AI%20infrastructure%20security/2026-10-19/DoW%20AI%20Strategy%20January%202026%20-%20Secure%20datacenter%20standards%20task.md) · tier 2 · report · 2026
- [SP 800-53 Control Overlays for Securing AI Systems Concept Paper](../sources/AI%20security%20and%20control/2026-10-20/SP%20800-53%20Control%20Overlays%20for%20Securing%20AI%20Systems%20Concept%20Paper.md) · tier 2 · report

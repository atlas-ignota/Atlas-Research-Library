---
type: source
kind: report
title: "IBM 4769-001 Enterprise PKCS#11 HSM Cryptographic Coprocessor Security Module — FIPS 140-2 Non-Proprietary Security Policy"
author: ["IBM Corporation","atsec information security"]
issued: 2025-01-03
publisher: "IBM; hosted by NIST"
link: "https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp4553.pdf"
report-number: "Version1.5; CMVP4553"
accessed: 2026-10-13
license: "Reproduction/distribution only whole and intact, including the notice."
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering","Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# IBM 4769-001 Enterprise PKCS#11 HSM Cryptographic Coprocessor Security Module — FIPS 140-2 Non-Proprietary Security Policy

**Provenance.** Selected physical-security sections read by hardware reader with [certificate4553](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4553) and [NIST IUT list](https://csrc.nist.gov/projects/cryptographic-module-validation-program/modules-in-process/iut-list). Retain whole-and-intact notice if reproducing; no converted full text made.

**Who is behind it.** IBM/atsec authored validation policy; NIST records certificate state. Hardware assurance has a defined boundary and is not an AI-system test.

## Facts
- Envelope requires "No external physical monitoring" and hard tamper makes "The Module becomes permanently inoperative" (§4, p.30). Zeroization clears secrets in sub-milliseconds. As of 2025 policy; original mechanism description. ^f1
- Temperature events include "Shipping/Storage" below −38°C±3°C or above +90°C±2°C; hardness tests at −42°C/93°C (pp.30–32, Tables13–14). Same basis; original design/test conditions. ^f2
- Certificate 4553 is "Historical" due to sunsetting (registry Details). IBM 4770 CCA/EP11 appear in IUT with January 14, 2025/April 7, 2026 entries. As of access; original NIST status, testing is not completed validation. ^f3

## Views
- IBM presents automatic tamper response as protection inside the coprocessor boundary. No applicability to frontier-GPU thermal/power scale is demonstrated. ^v1

## Summary
This policy supplies a concrete physical-security design for a programmable HSM. Its envelope distinguishes destructive hard-tamper responses from softer reset events. Environmental thresholds and sub-millisecond secret clearing make the assurance claim more inspectable than a generic tamper-resistant product label. A prospective AI design can compare its own response path and exposure window against this established class of device.

Current validation status is a separate question. The described4769 module's FIPS 140-2 certificate is historical, and later4770 entries on NIST's implementation-under-test list do not constitute completed FIPS 140-3 validation. An old Level 4 design remains useful engineering evidence even when its certificate cannot support a new current-validation claim.

Library inference: an inference appliance must preserve far more than an HSM's keys. Weight plaintext, active memory, interconnect traffic and loaded computation can all matter. The enclosure, detection circuitry and zeroization design need to cover the particular protected artifact, including data outside a small secure element. A payment-oriented cryptographic boundary cannot be assumed to encompass accelerator memory.

The paper does not disclose an AI integration budget, build duration or rack-scale demonstration. Its strongest contribution is therefore a requirements comparison: identify what must be destroyed, how fast, under which environmental and access conditions, and which parts remain trusted. A future acceptance test should establish those properties on the actual inference hardware and exact firmware configuration.

## Key numbers
- Sub-millisecond clearing;−38°C±3°C/+90°C±2°C trigger conditions (f1/f2).
- IUT entries 2025-01-14/2026-04-07 are submission-status dates (f3).

## Methods and limits
Validation policy and registry status, not new testing. Physical design is established; current140-3 Level 4 certification, GPU compatibility and full-model protection are not established.

## Full-text availability — 2026-10-13

The security policy permits reproduction only whole and intact; this text conversion omits figures/layout. The notice permits only a "whole and intact" reproduction. The original PDF remains the appropriate form for consultation.

---
type: topic
title: "Minimum equipment lists and time-limited degraded operation"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Minimum equipment lists and time-limited degraded operation

**Scope.** Aviation permission to operate with identified unavailable equipment: approved lists, operational restrictions, repair intervals, extension authority and combined-defect constraints. Neighbours are [[Machinery stopping and functional safety standards]], [[Restart authorization and organizational safety recovery]] and [[Regulatory change control for safety-critical systems]].

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. These texts specify permissions and obligations. They provide no dispatch-exposure denominator or measured accident reduction; rules for different operating categories must remain separate.

## Overview

- **US airline relief requires an approved list and crew access to its conditions.** The Part 121 provision ties takeoff permission to MEL approval, records and operating limitations [14 CFR 121.628 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/14%20CFR%20121.628%20-%20Airline%20dispatch%20with%20inoperable%20equipment.md).
- **EASA repair categories use distinct clocks and constrained exceptions.** Category A is item-specific; B/C/D specify 3/10/120 calendar days excluding discovery day, while the operator rule controls extension and expiry [CS-MMEL f1](../sources/AI%20security%20and%20control/2026-10-19/EASA%20CS-MMEL%20Issue%203%20-%20Rectification%20intervals%20and%20compensating%20measures.md) [ORO.MLR.105 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/EASA%20ORO.MLR.105%20-%20MEL%20approval%20expiry%20and%20extensions.md).
- **FAA general-aviation guidance expressly excludes the usual A–D intervals.** The applicable proviso or next required inspection governs disposition instead [FAA AC 91-67A f1–f3](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%2091-67A%20-%20Part%2091%20deferral%20and%20inspection%20limits.md).

## Facts

### Approval, pilot information and excluded equipment

- Part 121 requires an approved MEL, operations specifications and direct preflight crew access; essential equipment and specified mandatory equipment cannot receive ordinary MEL relief [14 CFR 121.628 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/14%20CFR%20121.628%20-%20Airline%20dispatch%20with%20inoperable%20equipment.md).
- Part 91 separately provides an approved-MEL route and a restricted no-MEL route requiring removal or deactivation, placarding and a hazard determination by an appropriately rated person [14 CFR 91.213 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/14%20CFR%2091.213%20-%20Inoperative%20instruments%20and%20equipment.md).

### Repair clocks, extension and interacting deferrals

- EASA specifies item-dependent category A and 3/10/120-day B/C/D intervals, excluding discovery day. It prohibits using two MMEL items simultaneously when one supplies the other's mitigation [CS-MMEL f1–f4](../sources/AI%20security%20and%20control/2026-10-19/EASA%20CS-MMEL%20Issue%203%20-%20Rectification%20intervals%20and%20compensating%20measures.md).
- The European operator rule requires approval and intervals at least as restrictive as the MMEL. Its one-time B/C/D extension requires exceptional circumstances, assigned responsibility, notification and a repair plan; operation after expiry needs rectification or a valid extension [ORO.MLR.105 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/EASA%20ORO.MLR.105%20-%20MEL%20approval%20expiry%20and%20extensions.md).
- FAA airline guidance describes 3/10/120-day B/C/D intervals but its D095 continuing authorization allows one-time extensions for B/C only, with office notification within 24 hours. Further extension requires separate approval; these are guidance descriptions of authorization terms [FAA AC 120-125 f1–f5](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%20120-125%20-%20Airline%20MEL%20repair%20categories%20and%20extensions.md).
- FAA's Part 91 guidance says A–D intervals do not apply to that MEL approval route. It permits specified repair, replacement, removal or inspection by the applicable proviso interval or next required inspection, whichever comes first; preflight deferral must be complete before takeoff [FAA AC 91-67A f1–f4](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%2091-67A%20-%20Part%2091%20deferral%20and%20inspection%20limits.md).

## Views

- EASA and FAA recommend considering workload, operational environment and combined failures when granting relief. Their requirements and guidance supply no empirical estimate of the resulting risk [EASA v1](../sources/AI%20security%20and%20control/2026-10-19/EASA%20CS-MMEL%20Issue%203%20-%20Rectification%20intervals%20and%20compensating%20measures.md) [FAA v1](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%20120-125%20-%20Airline%20MEL%20repair%20categories%20and%20extensions.md).

## Contradictions

The European B/C/D extension and US airline B/C authorization have different scope. FAA general-aviation disposition rules also differ; these are jurisdiction and operating-category differences rather than a single universal bypass allowance.

## Key numbers

- B/C/D: 3/10/120 calendar days excluding discovery day in the inspected EASA specification and FAA airline guidance [EASA f1](../sources/AI%20security%20and%20control/2026-10-19/EASA%20CS-MMEL%20Issue%203%20-%20Rectification%20intervals%20and%20compensating%20measures.md) [FAA f2](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%20120-125%20-%20Airline%20MEL%20repair%20categories%20and%20extensions.md).

## Open questions

## Gaps

Actual operator authorizations, deferral histories, extension use, compliance rates and safety outcomes were not supplied by these sources.

## Sources

- [14 CFR 121.628 — Inoperable instruments and equipment](../sources/AI%20security%20and%20control/2026-10-19/14%20CFR%20121.628%20-%20Airline%20dispatch%20with%20inoperable%20equipment.md) · tier 1 · legislation · 2026
- [14 CFR 91.213 — Inoperative instruments and equipment](../sources/AI%20security%20and%20control/2026-10-19/14%20CFR%2091.213%20-%20Inoperative%20instruments%20and%20equipment.md) · tier 1 · legislation · 2025
- [Certification Specifications and Guidance Material for Master Minimum Equipment List (CS-MMEL), Issue 3](../sources/AI%20security%20and%20control/2026-10-19/EASA%20CS-MMEL%20Issue%203%20-%20Rectification%20intervals%20and%20compensating%20measures.md) · tier 1 · standard · 2021
- [Easy Access Rules for Air Operations, Revision 24 — ORO.MLR.105 Minimum equipment list](../sources/AI%20security%20and%20control/2026-10-19/EASA%20ORO.MLR.105%20-%20MEL%20approval%20expiry%20and%20extensions.md) · tier 1 · legislation · 2026
- [AC 120-125 — Development and Use of an Operator’s MEL, NEF Program, and CDL for Operations Under 14 CFR Parts 91K, 121, 125, and 135](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%20120-125%20-%20Airline%20MEL%20repair%20categories%20and%20extensions.md) · tier 1 · report · 2023
- [AC 91-67A — Minimum Equipment Requirements for General Aviation Operations Under 14 CFR Part 91, § 91.213](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%2091-67A%20-%20Part%2091%20deferral%20and%20inspection%20limits.md) · tier 1 · report · 2023

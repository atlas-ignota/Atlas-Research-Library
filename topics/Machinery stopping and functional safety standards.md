---
type: topic
title: "Machinery stopping and functional safety standards"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Machinery stopping and functional safety standards

**Scope.** Emergency-stop behavior, reset and availability, PL/SIL integrity requirements, verification and application-specific validation. [[Industrial safety-system compromise, bypasses and independence]] covers attacks on protective systems; [[Humanoid robot functional safety and certification]] covers complete humanoid systems.

**Read this first.** This is an organization of source notes, not a new standards interpretation. Several records cover only public catalogue descriptions. Teaching examples, calculated integrity targets, manufacturer ratings and measured stopping distances retain their separate evidentiary status.

## Overview

- **IEC separates a safety function from its required integrity.** Its 2004 guide distinguishes what the function does from how reliably it does it; the complete sensor-to-actuator path belongs in the assessment ([IEC 2004 f1, f3](../sources/AI%20security%20and%20control/2026-10-19/Functional%20safety%20and%20IEC%2061508%20-%20A%20basic%20guide.md)).
- **Stop categories describe behavior, rather than fault-tolerance architecture.** Jühling explains immediate power removal, controlled stopping followed by removal, and monitored retained power, including a risk-based exception ([Jühling 2022 f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Electrical%20equipment%20of%20machines%20-%20ISSA%20Juehling%202022.md)).
- **Public guidance gives a minimum, while risk assessment can demand more.** IDEC reproduces PLr c or SIL 1 as the ISO 13850 floor; IPAnema specifies PL e for its application ([IDEC f1](../sources/AI%20security%20and%20control/2026-10-19/ISO%2013850%20guidance%20-%20IDEC.md), [Martin et al. 2026 f1](../sources/AI%20security%20and%20control/2026-10-19/IPAnema%20Safe%20-%20A%20Cable-Driven%20Parallel%20Robot%20for%20Safe%20Operation%20Above%20People.md)).
- **Controlled braking tests do not measure rare stop failures.** IPAnema reports a 0.233 m maximum in 50 stated trials; the UR20 manual gives a manufacturer integrity rating rather than an observed field failure rate ([Martin et al. 2026 f4](../sources/AI%20security%20and%20control/2026-10-19/IPAnema%20Safe%20-%20A%20Cable-Driven%20Parallel%20Robot%20for%20Safe%20Operation%20Above%20People.md), [Universal Robots f1](../sources/AI%20security%20and%20control/2026-10-19/UR20%20PolyScope%20X%20User%20Manual%20-%20Stop%20functions.md)).

## Facts

### Stop behavior, resetting and availability

- Jühling’s 2022 IEC 60204-1 teaching slides distinguish categories 0/1/2 and describe monitored standstill when removing actuator power would add risk. Resetting must not itself restart motion; these are explanatory requirements, not test results ([Jühling 2022 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/Electrical%20equipment%20of%20machines%20-%20ISSA%20Juehling%202022.md)).
- IEC’s public IEC 60204-1 record covers coordinated groups of machines and identifies emergency-stop/safe-torque-off revisions. It dates AMD1 to September 15, 2021; its paid operative clauses were not read ([IEC 2016/2021 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/IEC%2060204-1%20-%20Official%20electrical%20machinery%20scope.md)).
- ISO’s public ISO 13850 record covers emergency stops independently of energy type and refers electrical realization to IEC 60204-1. Its September 2026 revision status does not mean a replacement edition has been issued ([ISO 2015 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/ISO%2013850%20-%20Official%20scope%20and%20edition%20status.md)).
- IDEC’s vendor guidance reproduces a minimum PLr c/SIL 1 requirement, intentional human reset and a permanently available machine stop for detachable/wireless stations. Application risk or type-C standards can require more ([IDEC f1-f3](../sources/AI%20security%20and%20control/2026-10-19/ISO%2013850%20guidance%20-%20IDEC.md)).

### Integrity scope and engineering evidence

- IEC’s 2004 guide separates function and integrity requirements, includes the entire sensor/logic/communications/actuator path, and gives a hypothetical 5 mm/one-second/SIL2 blade specification. The example is not measured emergency-stop performance ([IEC 2004 f1-f4](../sources/AI%20security%20and%20control/2026-10-19/Functional%20safety%20and%20IEC%2061508%20-%20A%20basic%20guide.md)).
- IFA’s 2025 guidance maps PL a–e to hourly dangerous-failure-frequency bands and requires planned analysis/testing for validation. Its earlier PL c circuit calculation depends on component/cycling assumptions; neither the bands nor the example are observed fleet failure rates ([IFA 2025/2019 f2-f4](../sources/AI%20security%20and%20control/2026-10-19/Functional%20safety%20of%20machine%20controls%20-%20IFA%202025%20and%202019.md)).
- IEC’s IEC 61508-1 catalogue identifies a generic framework for sector standards and applications without one, but supplies no machine-specific SIL assignment or compliance finding ([IEC 2010 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/IEC%2061508-1%20-%20Official%20general%20functional%20safety%20scope.md)).
- IEC’s consolidated IEC 62061 catalogue covers high/continuous-demand machinery control-system integration/validation while excluding complex programmable subsystem design. Its revision summary mentions periodic testing and verification/validation independence; no product compliance result is reported ([IEC 2026 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/IEC%2062061%20-%20Machinery%20functional%20safety%20and%202026%20amendment.md)).
- ISO’s ISO 13849-1 abstract covers high/continuous-demand applications, does not choose each application’s functions or required PL, and does not provide specific cybersecurity measures. Only its public scope was read ([ISO 2023 f1-f3](../sources/AI%20security%20and%20control/2026-10-19/ISO%2013849-1%20-%20Official%20scope%20and%20application%20limits.md)).

### Application validation and integration

- Martin and colleagues’ IPAnema paper reports a PL e requirement, PAScal verification, code review/unit tests and injected pose/speed/electrical faults. Five positions with ten braking repetitions each produced a maximum 0.233 m against a 0.3 m allowance; this is author-reported controlled testing, without a dangerous-failure-rate denominator ([Martin et al. 2026 f1-f4](../sources/AI%20security%20and%20control/2026-10-19/IPAnema%20Safe%20-%20A%20Cable-Driven%20Parallel%20Robot%20for%20Safe%20Operation%20Above%20People.md)).
- Universal Robots’ version-specific UR20 manual describes a category 1 emergency stop and category 2 safeguard stop, with PL d/architecture Category 3 and per-function PFHD rating. Integration adds external-device contributions; pressing the button is a functional check rather than a rare-failure measurement ([Universal Robots f1-f4](../sources/AI%20security%20and%20control/2026-10-19/UR20%20PolyScope%20X%20User%20Manual%20-%20Stop%20functions.md)).

## Views

- IFA cautions that numerical PL/SIL/ASIL correspondence does not establish equivalent assurance; individual requirements and validation scope must be compared ([IFA 2025 v1](../sources/AI%20security%20and%20control/2026-10-19/Functional%20safety%20of%20machine%20controls%20-%20IFA%202025%20and%202019.md)).
- Martin and colleagues argue their safety design supports above-person operation and transfer to related robots. This is the designers’ conclusion, without independent certification or a statistical rare-failure confidence claim ([Martin et al. 2026 v1](../sources/AI%20security%20and%20control/2026-10-19/IPAnema%20Safe%20-%20A%20Cable-Driven%20Parallel%20Robot%20for%20Safe%20Operation%20Above%20People.md)).

## Contradictions

Jühling’s simplified category-0/1 rule has an explicit retained-power exception in the same deck. The UR manual’s simplified footnote and its separate safeguard-stop behavior should retain their application and version boundaries; no universal claim that removing all power is safest follows ([Jühling 2022 f1-f2](../sources/AI%20security%20and%20control/2026-10-19/Electrical%20equipment%20of%20machines%20-%20ISSA%20Juehling%202022.md), [Universal Robots f2-f3](../sources/AI%20security%20and%20control/2026-10-19/UR20%20PolyScope%20X%20User%20Manual%20-%20Stop%20functions.md)).

## Key numbers

- IFA’s PL e band is [10^-8, 10^-7) dangerous failures per hour; it is a design criterion ([IFA 2025 f2](../sources/AI%20security%20and%20control/2026-10-19/Functional%20safety%20of%20machine%20controls%20-%20IFA%202025%20and%202019.md)).
- IPAnema: maximum 0.233 m in the stated 5 × 10 braking trial design, versus a 0.3 m allowance ([Martin et al. 2026 f4](../sources/AI%20security%20and%20control/2026-10-19/IPAnema%20Safe%20-%20A%20Cable-Driven%20Parallel%20Robot%20for%20Safe%20Operation%20Above%20People.md)).

## Open questions

No existing Q-note is linked for these machinery-specific requirements; the unresolved measurements are listed below.

## Gaps

Observed full-stop dangerous failures per demand or operating hour, complete certification scopes and independent adversarial tests of the installed sensor-to-actuator chain are absent. The public catalogues cannot substitute for unread operative clauses or later amendments.

## Sources
- [Functional safety and IEC 61508: A basic guide](../sources/AI%20security%20and%20control/2026-10-19/Functional%20safety%20and%20IEC%2061508%20-%20A%20basic%20guide.md) · tier 1 · report · 2004
- [IPAnema Safe: A Cable-Driven Parallel Robot for Safe Operation Above People](../sources/AI%20security%20and%20control/2026-10-19/IPAnema%20Safe%20-%20A%20Cable-Driven%20Parallel%20Robot%20for%20Safe%20Operation%20Above%20People.md) · tier 1 · paper · 2026

- [Electrical equipment of machines according to IEC 60 204-1](../sources/AI%20security%20and%20control/2026-10-19/Electrical%20equipment%20of%20machines%20-%20ISSA%20Juehling%202022.md) · tier 2 · report · 2022
- [Funktionale Sicherheit von Maschinensteuerungen – Anwendung der DIN EN ISO 13849 –](../sources/AI%20security%20and%20control/2026-10-19/Functional%20safety%20of%20machine%20controls%20-%20IFA%202025%20and%202019.md) · tier 2 · report · 2025
- [IEC 60204-1:2016 — Safety of machinery — Electrical equipment of machines — Part 1: General requirements](../sources/AI%20security%20and%20control/2026-10-19/IEC%2060204-1%20-%20Official%20electrical%20machinery%20scope.md) · tier 3 · standard · 2016
- [IEC 61508-1:2010 — Functional safety of electrical/electronic/programmable electronic safety-related systems — Part 1: General requirements](../sources/AI%20security%20and%20control/2026-10-19/IEC%2061508-1%20-%20Official%20general%20functional%20safety%20scope.md) · tier 3 · standard · 2010
- [IEC 62061:2021+AMD1:2024+AMD2:2026 CSV — Safety of machinery — Functional safety of safety-related control systems](../sources/AI%20security%20and%20control/2026-10-19/IEC%2062061%20-%20Machinery%20functional%20safety%20and%202026%20amendment.md) · tier 3 · standard · 2026
- [ISO 13849-1:2023 — Safety of machinery — Safety-related parts of control systems — Part 1: General principles for design](../sources/AI%20security%20and%20control/2026-10-19/ISO%2013849-1%20-%20Official%20scope%20and%20application%20limits.md) · tier 3 · standard · 2023
- [ISO 13850:2015 — Safety of machinery — Emergency stop function — Principles for design](../sources/AI%20security%20and%20control/2026-10-19/ISO%2013850%20-%20Official%20scope%20and%20edition%20status.md) · tier 3 · standard · 2015
- [ISO 13850](../sources/AI%20security%20and%20control/2026-10-19/ISO%2013850%20guidance%20-%20IDEC.md) · tier 2 · webpage
- [UR20 PolyScope X User Manual — Software 10.6, document version 10.7.281](../sources/AI%20security%20and%20control/2026-10-19/UR20%20PolyScope%20X%20User%20Manual%20-%20Stop%20functions.md) · tier 2 · report
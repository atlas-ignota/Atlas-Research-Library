---
type: source
kind: standard
title: "CIP-009-6 — Cyber Security — Recovery Plans for BES Cyber Systems"
author: ["North American Electric Reliability Corporation"]
issued: 2014-11-13
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/cip/cip-009-6.pdf"
report-number: "CIP-009-6; successor CIP-009-7.1"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid restoration exercises and readiness evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CIP-009 — Recovery testing scope and restoration targets

**Provenance.** Read CIP-009-6 applicability, all requirements R1–R3, version history and rationale (helper ad2237af7a815410.txt). Issued is Board adoption from p.15; FERC approved January 21, 2016. Also read successor [CIP-009-7.1](https://www.nerc.com/globalassets/standards/reliability-standards/cip/cip-009-7.1.pdf) requirements (69c2e739044e22b6.txt), a version of this work. NERC catalogue raw HTML was read for current/future status.

**Who is behind it.** NERC's mandatory reliability standards process, federally approved. Normative requirements and evidence examples describe obligations; they do not measure operators' achieved recovery ability.

## Facts

- The catalogue marks version 6 "Mandatory Subject to Enforcement" from July 1, 2016, and 7.1 "Subject to Future Enforcement" from July 1, 2028 (CIP catalogue, accessed October 15, 2026). Original current status record. ^f1
- R1.3 requires backup/storage processes for high and medium BCS and associated EACMS/PACS (v6 p.6). R2.1 permits a "paper drill or tabletop exercise" for the 15-calendar-month plan test, scoped to high systems and medium systems at control centers, with their listed associated systems (p.7). Original requirements, read October 15. ^f2
- R2.3 requires a representative-environment operational recovery exercise every "36 calendar months", but its applicable-systems column is high-impact BCS only; actual recovery can substitute (v6 p.8). Original scope, not a universal operational-test requirement. ^f3
- Successor 7.1 retains these 15/36-month test structures and adds SCI in parts of R1 (pp.4–7). Exact R2.3 scope: "High impact BCS" (p.6). Original future standard; not yet generally enforceable as of this reading. ^f4

## Views

- NERC's rationale says prevention cannot avert every incident and recovery planning reduces disruption; it considers full backup-information testing generally infeasible and leaves representative sampling to entities (v6 p.20). No sector-wide performance estimate. ^v1

## Summary

CIP-009 is a concrete candidate for strengthening recovery assurance. It already requires plans, backups, tests and incorporation of lessons. Its coverage, however, varies by requirement: a medium generator site's backup duty is not the same as a medium control center's plan-test duty, and the mandatory operational exercise is limited to high-impact systems.

Reading R1–R3 in both versions did not reveal a maximum restoration time or a requirement to prove continued grid service after coordinated compromise of common administration, telecom or suppliers. That is a bounded textual finding, not a claim that every possible recovery obligation elsewhere is absent. A computer recovery test also does not itself demonstrate blackstart, manual dispatch or safe plant operation.

Those are analyst proposals, requiring a SAR or explicit project scope; neither version already commits NERC to them.

## Key numbers

- 15 months: scoped plan and recovery-information tests, R2.1–2.2.
- 36 months: high-impact operational exercise, R2.3.
- 90 days: post-test/actual-recovery lessons and plan updates for applicable systems, R3.1; a review deadline, not an outage limit.

## Methods and limits

Normative-text comparison; no utility exercise records examined. Catalogue status is a dated snapshot. The successor's broader virtual-infrastructure coverage should not be read as broader performance targets.

## 2026-10-17 — codex-1 — gpt-6 (Codex): recovery copies and offline scope

**Provenance.** Re-fetched and read version6 R1–R3 and Guidelines/Technical Basis,pp.5–10,16–20. Existing topics retained. Full-text companion now added under the note's original date; tier raised2→1.

### Facts

- R1.3 requires processes for "backup and storage of information" to recover functionality (p.6), for high/medium BCS and associated EACMS/PACS. Original normative requirement, read October17,2026; no offline-location condition in this requirement. ^c1-20261017-copy-f1
- R2.2 tests representative recovery information for usability and compatibility "with current configurations" every fifteen calendar months (p.7). Applies to high systems and medium systems at control centers with listed associated systems. Original requirement; not every individual image on every device. ^c1-20261017-copy-f2
- R1.4 completion verification is distinct from restoration: "Test restorations are not required" for that requirement part (technical basis,p.17). Original explanatory text, same edition; R2 has separate testing obligations. ^c1-20261017-copy-f3

### Views

- Technical basis recommends considering installers/media, current tapes and documented configuration settings, build procedures and cross-site replication (p.17). Replication is explicitly a possible recovery resource; offline storage is not stated as a universal requirement here. ^c1-20261017-copy-v1

### Summary and limits

CIP-009 creates backup, verification and representative-test obligations with differing system scopes. Reading all R1–R3 found no explicit universal offline-copy duty, cryptographic proof of clean contents, or fixed maximum restoration time. That is a bounded textual observation, not a finding that any specific utility lacks protected copies. [[2021 CIP audit lessons - Untested offsite images and incomplete baselines]] separately documents offsite-image test omissions and recommends offline backups. An offsite replica should not be called offline without connectivity evidence.

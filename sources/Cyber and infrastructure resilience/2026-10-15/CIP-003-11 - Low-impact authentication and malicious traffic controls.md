---
type: source
kind: standard
title: "CIP-003-11 — Cyber Security — Security Management Controls"
author: ["North American Electric Reliability Corporation"]
issued: 2024-12-10
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/cip/cip-003-11.pdf"
report-number: "CIP-003-11; Project 2023-04"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid reliability mandates and implementation timing"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CIP-003-11 — Low-impact authentication and malicious traffic controls

**Provenance.** Official standard Attachment 1, evidence examples and version history, plus the complete four-page [November 2024 implementation plan](https://www.nerc.com/globalassets/standards/reliability-standards/cip/cip-003-11_implementation_plan_november_2024.pdf). Date is Board adoption. The plan is a companion to this version. FERC approval is separately recorded in Order 918.

**Who is behind it.** NERC's industry standards process. Binding text when effective, not a field security assessment. The implementation plan explicitly accommodates prior vendor-monitoring investment, procurement, staffing and network changes.

## Facts

- New §3.1.2 says “Detect known or suspected malicious communications” for both inbound and outbound applicable electronic access; §3.1.3 says “Authenticate each user” before permitted access to the relevant networks (pp.16–17). Original normative scope; future enforcement as of October 15, 2026. ^f1
- Section 3.1.4 requires “Protect user authentication information” in transit, and §§3.1.5–3.1.6 retain vendor-access determination/disabling (p.17). The umbrella requires routable entry/exit between the asset and outside cyber systems and excludes time-sensitive Protection System communications (p.16). Original rule; not a requirement to inspect every internal serial link. ^f2
- MFA appears among evidence examples, while the normative requirement is authentication; the examples include usernames/passwords and other methods (pp.17,20). “Enforcement of multi-factor authentication (MFA)” is an example (p.20), not an unconditional MFA mandate. Original text comparison. ^f3
- Project 2023-04 followed LICRT, accepted by the Board November 2022 and SAR accepted March 22, 2023 (implementation plan p.2). The plan provides 36 months after the approval order's effective date, to the first quarter start (p.3); NERC's [live catalogue](https://www.nerc.com/standards/reliability-standards/cip) now lists July 1, 2029 and “Subject to Future Enforcement” (accessed October 15, 2026). Original project and status records. ^f4

## Views

- The drafting team justifies the schedule because expanding vendor-only detection to the broader applicable traffic population can require substantial architecture and equipment investment across large fleets (implementation plan p.2). No sector-wide cost measurement is supplied. ^v1

## Summary

Version 11 implements the main mandatory-control recommendations of the October 2022 low-impact criteria review. It merges vendor access into a broader electronic-access section, adds authentication before user-initiated access and protects credentials in transit, while retaining necessary-access controls and the ability to identify and disable vendor access. Shared Cyber Infrastructure supporting low-impact systems is expressly included.

The expansion from version 9 is meaningful, but bounded. It is broader than vendor traffic, yet still subject to the three conditions at the start of §3.1. Serial-only internal communications and the stated time-sensitive protection communications are not swept into the rule merely because the order summarizes its detection requirement as all traffic.

The standard does not require MFA in every case and does not impose a universal response-time target or a verified restoration endpoint. Those limits matter for workshop proposals: procurement language requiring credentials and monitoring cannot substitute for demonstrating that coordinated misuse fails and independent restoration still works.

The rule is approved, but July 2029 enforcement lies nearly three years beyond this reading. Its implementation plan includes an April 1, 2029 minimum for the new detection obligation; under the actual approved-order calendar, the later July 1, 2029 date governs.

## Key numbers

- Board adoption December 10, 2024; July 1, 2029 future enforcement: f4.
- 36 months from approval-order effectiveness, followed by quarter start; detection no earlier than the later of April 1, 2029 or the standard effective date (implementation plan p.3).

## Methods and limits

Normative requirements, non-exclusive evidence examples, implementation plan and live catalogue status. No deployment census or evidence of achieved protection. Version 10 supplies virtualization-related changes; version 11 builds on it rather than independently establishing every definition.

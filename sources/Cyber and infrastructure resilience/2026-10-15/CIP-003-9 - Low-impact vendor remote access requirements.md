---
type: source
kind: standard
title: "CIP-003-9 — Cyber Security — Security Management Controls"
author: ["North American Electric Reliability Corporation"]
issued: 2022-11-16
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/cip/cip-003-9.pdf"
report-number: "CIP-003-9"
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

# CIP-003-9 — Low-impact vendor remote access requirements

**Provenance.** Official standard, read R1/R2, Attachment 1 Sections 3–6 and version history. Date is Board adoption. Checked current NERC CIP catalogue: mandatory from April 1, 2026. FERC approval is a separate March 16, 2023 work, not the enforcement date.

**Who is behind it.** NERC standards process, subsequently approved by FERC. Binding minimum requirements within scope, not evidence of deployment quality or a vendor's compliance.

## Facts

- Attachment 1 §6.1 requires methods for “determining vendor electronic remote access”; §6.2 requires methods for “disabling vendor electronic remote access” (p.24). Applies where vendor electronic remote access has been established under §3.1 at assets containing lows. Original rule; enforceable April 1, 2026. ^f1
- Section 6.3 requires detection of “known or suspected inbound and outbound malicious communications” for vendor electronic remote access (p.24). Original rule; this clause is vendor-specific, not the later all-applicable-traffic control in CIP-003-11. ^f2
- Section 3.1 permits only necessary inbound/outbound routable access, excluding the specified time-sensitive protection/control communications; §3.2 authenticates dial-up connectivity per asset capability (p.22). Section 4 requires incident-response plans, tests at least every “36 calendar months”, and updates when needed within 180 days (pp.22–23). Original baseline requirements, not new vendor-only additions. ^f3
- NERC's [live catalogue](https://www.nerc.com/standards/reliability-standards/cip) shows “Mandatory Subject to Enforcement” and April 1, 2026, CIP-003-10 on July 1, 2028 and CIP-003-11 on July 1, 2029 (embedded catalogue data, accessed October 15, 2026). Original status record. ^f4

## Views

- No independent effectiveness assessment. The standard's security objective is mitigating risk through implemented access processes and low-impact cybersecurity plans; it does not quantify residual coordinated-attack risk. ^v1

## Summary

Version 9 is a real expansion of low-impact protection: the entity must be able to identify vendor remote access, disable it and detect malicious vendor communications. Describing lows as wholly outside cyber standards is therefore inaccurate as of this session.

The rule is narrower than applying CIP-013 procurement plans or the complete high/medium suite to every low device. It is also narrower than a universal multi-factor authentication mandate. The relevant Attachment 1 provisions do not require MFA for all low-impact routable remote users. They should not be advertised as doing so.

Low-impact controls remain organized around an asset or group of assets. Existing plan requirements cover awareness, physical access, necessary electronic access, response, and risks introduced by laptops/removable media. The new vendor clause addresses a particular shared-access mechanism while leaving broader controls to later work.

A disabling method is not demonstrated fleet-wide isolation: an exercise must establish which sessions, unattended service connections, credentials and field devices it actually contains, and whether operators retain a trusted recovery path.

## Key numbers

- Enforceable April 1, 2026; version 11 future July 1, 2029: f4.
- Incident-response plan testing ≤36 calendar months, conditional updating ≤180 days (Attachment 1 §4.5–4.6, p.23).

## Methods and limits

Read normative sections and version history; no independent implementation audits. Attachment 1 §3.1's three scope conditions also constrain §6. These controls alone provide neither a common-vendor capacity inventory nor tested restoration performance.

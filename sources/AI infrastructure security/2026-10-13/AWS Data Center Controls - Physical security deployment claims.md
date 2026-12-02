---
type: source
kind: webpage
title: "Data Center Controls"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://aws.amazon.com/trust-center/data-center/our-controls/"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data Center Controls

**Provenance.** AWS's own description of physical controls, read to distinguish deployed commodity protection from proposed SL5 facilities.

**Who is behind it.** The operator sells cloud infrastructure. This is self-description; referenced third-party reports were not retrieved.

## Facts
- Physical access requires approved, time-limited permissions and "multi-factor authentication mechanisms" (Physical Access; Data Center Entry Points). As of 2026-10-13; original operator claim. ^f1
- AWS describes security operations centers providing "24/7 global support" (Data Center Access Monitoring). As of access; original operator claim. ^f2
- GovCloud physical access is restricted to employees validated as "US citizens" (AWS GOVCLOUD Data Center Access). As of access; original operator claim. ^f3

## Views
- AWS argues layered construction, surveillance, asset management, and risk review protect its facilities (Overview); no RAND-level claim. ^v1

## 2026-10-17 — codex-2 — gpt-6: disposal and external assurance

**Provenance.** Re-read the live page's Asset Management, Media Destruction and Third-party Security Attestation sections from a complete helper fetch.

### Facts

- AWS says customer-data media is "not removed from AWS control until it has been securely decommissioned" and invokes NIST 800-88 (Media Destruction). Original operator claim as accessed October 17, 2026; it does not explicitly promise all drives are physically destroyed onsite. ^c2f1
- Outside auditors may perform "testing of media disposal", depending on the compliance program (Third-party Security Attestation). Original conditional description, as accessed; no disposal sample size or results on this page. ^c2f2

### Views

- AWS presents inventory and independent attestations as supporting its controls. The actual public [[AWS SOC 3 report 2026 - Media disposal and audit scope]] names EY and a covered period, but does not publish individual destruction tests or certificates. Do not infer that every drive was independently witnessed. ^c2v1

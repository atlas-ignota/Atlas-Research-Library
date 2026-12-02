---
type: source
kind: report
title: "Harden Baseboard Management Controllers"
author: ["National Security Agency","Cybersecurity and Infrastructure Security Agency"]
issued: 2023-06
publisher: "NSA and CISA"
link: "https://media.defense.gov/2023/Jun/14/2003241405/-1/-1/0/CSI_HARDEN_BMCS.PDF"
report-number: "U/OO/164464-23; PP-23-1426"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Harden Baseboard Management Controllers

**Provenance.** Four-page official Cybersecurity Information Sheet, June 2023 version 1.0, read in full. Found following the firmware-recovery guidance question. Harden Baseboard Management Controllers - NSA and CISA - Full text.

**Who is behind it.** NSA/CISA security guidance, not an incident-recovery trial. Its iLOBleed discussion cites [Eclypsium](https://eclypsium.com/blog/the-ilobleed-implant-lights-out-management-like-you-wouldnt-believe/), which repeats Amnpardaz; that is not a second independent case.

## Facts
- Ordinary security features including TPM attestation are described as "ineffective at mitigating a compromised BMC" (pp.1–2). As of June 2023; original agency guidance, not a measured product comparison. ^f1
- "The presence of a TPM does not guarantee that BMC integrity data is collected." (p.3, action 6). As of June 2023; original qualification of attestation coverage. ^f2
- BMC maintenance is separate: "OS patch maintenance solutions do not deliver BMC updates." (p.3). As of June 2023; original operational guidance. ^f3

## Views
- NSA/CISA recommend monitoring supported BMC integrity signals, periodically capturing firmware, and moving sensitive workloads to hardware auditing both BMC and platform firmware (p.3, actions 5–7). They do not quantify effectiveness or prescribe a universal compromised-board replacement rule. ^v1

## Summary
A functioning host OS, EDR agent or TPM is insufficient evidence of management-controller integrity. The guide advocates device-specific monitoring and better hardware where existing systems lack it.

## Key numbers
- Monthly or quarterly update checks (pp.2–3, action 4) are maintenance cadence, not incident-recovery duration.

## Methods and limits
Engineering guidance without recovery trial, time/cost measurements, or a victim clean-baseline endpoint. Some BMC updates need host restart; others can restart the controller independently.

## Surviving-controller assumptions — 2026-10-15 — codex-1 — gpt-6 (Codex)

### Provenance
Re-read the original June 2023 PDF, pp.1–3, from a fresh fetch-source retrieval; parallel reader independently inspected it. Existing topics retained.

### Facts
- BMC operation continues "even when the system is shut down" (p.1, Summary); it starts when power is supplied rather than depending on a booted host. Original agency description, June 2023. ^f-c1-20261015-oob-1
- Network hardening includes an "Administrative VLAN" with limited reachable endpoints and restricted internet access (p.2, action2). Same edition; original recommendation, not a measured separation test. ^f-c1-20261015-oob-2

### Views
Library inference: ordinary host power-off does not necessarily reset or remove the BMC's power. A compromised BMC needs its own independently trusted recovery path; its out-of-band label is insufficient. Host-local configuration and bridge exposure also need equipment-specific checking; see [[Dell iDRAC9 - Host Local Configuration Authority]] and [[OpenBMC CVE-2019-6260 - Host Bridges Defeated Controller Separation]]. ^v-c1-20261015-oob-1

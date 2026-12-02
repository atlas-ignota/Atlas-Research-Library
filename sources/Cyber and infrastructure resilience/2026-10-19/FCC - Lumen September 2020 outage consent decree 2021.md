---
type: source
kind: judgment
title: "In the Matter of CenturyLink, Inc. nka Lumen Technologies, Inc. — Order and Consent Decree"
author: ["Federal Communications Commission"]
issued: 2021-12-17
publisher: "Federal Communications Commission"
link: "https://docs.fcc.gov/public/attachments/DA-21-1543A1.pdf"
report-number: "DA 21-1543; EB-SED-21-00032071"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["911 outages, provider reliability duties and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# In the Matter of CenturyLink, Inc. nka Lumen Technologies, Inc. — Order and Consent Decree

**Provenance.** Original FCC adopting order and consent decree, read background §§3–8, admission and compliance structure. Found with the same-event Intrado decree: [[FCC - Intrado September 2020 outage consent decree 2021]].

**Who is behind it.** FCC Enforcement Bureau and CenturyLink, renamed Lumen. The decree relies on Lumen's responses; several technical statements are explicitly what CenturyLink "understands" occurred at its vendor, rather than a separately observed vendor test. The company accepts background §§4–8 as accurate for settlement (§15).

## Facts

- CenturyLink hired Intrado Life & Safety for critical routing and caller-number/location delivery in seven states (§4, Consent Decree p.2; PDF p.4): "critical NG911 routing services". Original stipulated provider-chain description, September 2020. ^f1
- Lumen's account says new traffic managers with a "blank" configuration synchronized with production, overwriting routing data (§5, decree p.3). Its account of vendor laboratory testing says an "active configuration that mirrored the production devices" was used (§6, p.3), masking the effect of synchronization. September 2020 event; original Lumen representation about its contractor, compared with Intrado's own decree. ^f2
- CenturyLink experienced "a one hour and 17 minute outage" affecting specified PSAPs in Arizona, Colorado, Minnesota, North Carolina, North Dakota, South Dakota and Utah (§7, decree p.3), causing "the failure of thousands of 911 calls" it was responsible for transmitting. Original operator-derived settlement account; not an additional independent total to add to Intrado's calls. ^f3
- The adopting order, released December 17, 2021, says the company will "pay a $3,800,000 civil penalty" (Order §1, PDF p.1); the attached decree calls it a settlement amount (§1, PDF p.3). Original agreed disposition, not proof of payment receipt. ^f4
- The company accepts responsibility "regardless of any alleged failures by its subcontractors" (§7, decree p.3). It timely notified some PSAPs but notified others late or incompletely (§8, pp.3–4). Original admission and factual account as settled December 2021. ^f5

## Views

- FCC and Lumen require a senior compliance officer with budgetary authority and a compliance plan (§§16–17, decree p.4 onward). The legal response assigns responsibility to the carrier despite outsourcing; it does not measure whether the revised arrangements eliminated common-mode failure. ^v1

## Summary

Lumen supplied covered 911 service but contracted the core NG911 routing work to Intrado Life & Safety. The same September 28, 2020 production synchronization fault that appears in Intrado's decree therefore also disrupted Lumen's ability to deliver calls. The record reports 77 minutes of lost service to certain PSAPs across seven states and thousands of failed calls under Lumen's responsibility.

The account usefully distinguishes laboratory and installation conditions. According to Lumen's understanding of Intrado's testing, the test equipment carried routing configuration identical to the active test system. Synchronization therefore had no visible routing consequence in the laboratory. The newly introduced production devices instead had blank configurations, so the same behavior destroyed useful production settings. This is the carrier's account of its contractor and should retain that attribution.

The December 17, 2021 order adopts a $3.8 million civil penalty and compliance plan. Carrier responsibility covers both call transmission and notification to PSAPs, even where the contractor caused the failure or supplied incomplete information. The separate Intrado decree describes the same underlying outage. Differences in geographic and call populations should be preserved rather than treated as separate incidents or simply summed.

## Key numbers

- 77 minutes and certain PSAPs in seven named states: decree §7, p.3; fact f3.
- $3,800,000 agreed December 17, 2021: Order §1; fact f4.

## Methods and limits

Negotiated enforcement record; some vendor-mechanism details are second-hand Lumen representations. No complete attempted-call denominator, unique caller count or independent payment confirmation. Intrado's tier-1 note retains the companion full text.

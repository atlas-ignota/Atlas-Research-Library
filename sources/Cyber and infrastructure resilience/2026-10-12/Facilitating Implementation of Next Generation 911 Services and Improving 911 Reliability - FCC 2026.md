---
type: source
kind: legislation
title: "Facilitating Implementation of Next Generation 911 Services (NG911); Improving 911 Reliability"
author: ["Federal Communications Commission"]
issued: 2026-07-10
publisher: "Federal Register, 91 FR 42794–42843"
link: "https://www.govinfo.gov/content/pkg/FR-2026-07-10/pdf/2026-13998.pdf"
report-number: "FCC 26-39; FR document 2026-13998"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Gas and telecommunications during prolonged blackouts"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Facilitating Implementation of Next Generation 911 Services (NG911); Improving 911 Reliability

**Provenance.** Official final-rule publication; read backup-power provisions and deferred-compliance text. Same work: FCC Second Report and Order, adopted June 25/released June 26, 2026. [Current codification](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-9/subpart-H/section-9.19). Full text: Facilitating Implementation of Next Generation 911 Services and Improving 911 Reliability - FCC 2026 - Full text.

**Who is behind it.** US communications regulator; normative reliability benchmarks, not measurements of installed autonomy.

## Facts

- Legacy direct-PSAP central offices retain "at least 24 hours at full office load"; selective routers retain "at least 72 hours at full office load" (§9.19(c)(2), FR p.42841). Original rule, July 2026. ^f1
- Specified IP core facilities use an "uninterruptible and continuous power supply" plus automatic geographically diverse failover benchmark (same provision). Original 2026 rule; alternative measures can be certified. ^f2
- New compliance is deferred "18 months" after a Public Notice (§9.19(d), p.42841), rather than measured from publication. Original schedule, 2026. ^f3

## Views

- FCC treats IP failover as a different reliability architecture; no general cellular-access autonomy guarantee follows. ^v1

## Summary

The benchmarks cover specified 911 service facilities. They cannot be generalized to every originating cell site or broadband connection.

Library inference: use this as an example of specifying service scope before stating endurance. Define which restoration links must work, which endpoints they serve, the service they provide and their response to a power-transfer failure. Record the difference between a continuous-power arrangement and a fuel reserve with a fixed operating duration.

A reliable core does not establish a reliable path from a field crew to the core. Geographical failover can also depend on functioning routing and controls; a blackout demonstration does not by itself establish resilience to malicious control.

For current compliance claims, distinguish publication, effectiveness, the later Public Notice and the resulting deadline. The rule became effective August 10, 2026, while relevant new obligations have the deferred schedule above. This reading did not find or verify issuance of that subsequent notice; avoid assigning a calendar compliance date.

## Key numbers

- 24/72 hours: legacy core, [[#^f1]].
- 18 months: notice-triggered transition, [[#^f3]].

## Methods and limits

Normative certification framework, allowing alternatives; transport/aggregation facilities are outside the IP core power benchmark. No field autonomy census.

## 2026-10-19 — codex-2 — gpt-6

**Provenance.** Re-read the same Federal Register final-rule edition, especially FR pp.42794,42820,42840–42842, to cover emergency-call reliability beyond backup power. Same work: [FCC 26-39](https://docs.fcc.gov/public/attachments/FCC-26-39A1.pdf), adopted June 25 and released June 26, 2026, as stated in the Register's supplementary information. The Register edition is a summary and final regulatory text; the existing full text retains that edition. No duplicate note made. Original federal regulatory source; normative requirements and agency rationale, not measured uptime.

### Facts

- The final rule's general effective date is "August 10, 2026" (DATES, FR p.42794), but specified information-collection compliance dates await a later notice. Section 9.19(d) delays the new provider classes and IP benchmarks until "18 months from the date of issuance of a Public Notice" (p.42841). Original July 10, 2026 publication. This run's searches did not establish issuance of that triggering notice; no calendar deadline is inferred. ^c2-20261019-f1
- The covered-provider definition explicitly reaches NGCS, ESInet, certain location servers, legacy/IP gateways, major IP transport, 911 IP aggregation and interstate inter-ESInet facilities (§9.19(a)(4), p.42840). Major transport uses an "OC48)/2.5 Gbps" capacity threshold and traffic from "two or more OSPs", excluding the facility provider's own originated traffic (§9.19(a)(12)). Original 2026 rule; the definition is conditional rather than universal coverage of all Internet transit or all gateways. ^c2-20261019-f2
- Reliability obligations require "physical diversity, operational integrity, and network monitoring" (§9.19(b), p.42841). The IP diversity benchmark permits automatic rerouting, load balancing and geographically distributed facilities; legacy circuits retain yearly diversity audits and tagging (§9.19(c)(1), p.42841). Original 2026 rules; filing frequency and ongoing technical practices are different duties. ^c2-20261019-f3
- The Commission replaces annual reliability filings with a "one-time initial certification" plus updates following material change (Oversight, p.42820; §9.20(a)(2), pp.42841–42842). Updates generally are due "within 90 days of discovery" of a material change, with express exceptions for timely-remedied changes, specified incremental improvements and pro forma ownership changes (§9.20(a)(2)(ii), p.42842). Original 2026 change to the 2013/2022 filing approach; do not present annual filing as the unchanged current rule. ^c2-20261019-f4
- Newly covered providers without a prior certification must file identification attestations within six months of the specified notice; initial reliability certifications and one-time NGCS/ESInet interoperability reports are notice-triggered at 18 months (§9.20(a)(1),(a)(2),(b), pp.42841–42842). The report covers "specific actions and plans" for interoperability (§9.20(b)), rather than certifying completed interoperability testing. Original prospective schedule. ^c2-20261019-f5
- Statewide, territorial and tribal 911 Authorities may request relevant certifications/reports following the initial compliance date; providers must supply them "within 14 days of a request", with permitted confidentiality terms and geographic redactions (§9.20(d), p.42842). Original 2026 oversight mechanism, not unrestricted public access. ^c2-20261019-f6
- For §4.9(h) PSAP notification, the expanded covered-provider definition is expressly limited to classes A–D (§9.19(a)(4)(i)(J), p.42840). Original 2026 scope qualification; expanding reliability coverage does not automatically impose that particular covered-provider notification duty on every newly included class. Other OSP obligations require separate analysis. ^c2-20261019-f7

### Views

- FCC argues that annual filing often yields little useful new information when networks are unchanged and that network-level, per-state reporting better fits IP architectures (Reliability Certification Process, p.42820). It presents the revised cadence as burden reduction with continuing accountability; the source does not measure whether that oversight design improves outage frequency or duration. ^c2-20261019-v1

### Summary and limits

The 2026 order changes both the covered network and the evidence providers file. It recognizes more of the upstream NG911 transport, aggregation, gateway and interconnection chain, with provider-count and capacity limits. It allows IP redundancy mechanisms as the main physical-diversity demonstration, while keeping annual audits for legacy circuits. It also replaces annual certification with initial filings and material-change updates. Those changes must be kept apart: reducing filing frequency does not eliminate the underlying reasonable-measures obligation.

The initial identification, certification, interoperability and technical-compliance schedules depend on later notices. General August 2026 effectiveness alone does not establish that every new provider class already owes every filing. Reports describing actions and plans are not an observed test result, and state access subject to confidentiality is not a public network-inventory release. The prior 2013 framework and 2022 notification harmonization now have separate source notes for historical use.

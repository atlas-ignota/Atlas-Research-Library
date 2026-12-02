---
type: source
kind: report
title: "Sierra:21 — Living on the Edge: Supply Chain Vulnerabilities in OT/IoT Routers"
author: ["Amri, Amine", "Dashevskyi, Stanislav", "Guiot, Simon", "La Spina, Francesco"]
issued: 2023-12-06
publisher: "Forescout Research \u2014 Vedere Labs"
link: "https://www.forescout.com/resources/sierra21-vulnerabilities/"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Sierra:21 — Living on the Edge: Supply Chain Vulnerabilities in OT/IoT Routers

**Provenance.** Original vendor research, found through SIERRA:21 searches. Read executive, impact and mitigations; visually checked cover and p. 10. Cover dates this edition December 6, 2023; do not substitute the December 5 announcement date. The landing-page conversion contains only a title; the actual report is its [embedded PDF](https://www.forescout.com/resources/sierra21-vulnerabilities/fs_sierra21_report_12062023_01_02-1/).

**Who is behind it.** Forescout researchers sell OT-security products. Original laboratory and Shodan observations; customer-sector observations use the firm's selected Device Cloud population.

## Facts

- Figure 2 reports "86,174" internet-exposed ACEmanager instances, including 68,605 US instances (p. 10). As of this December 2023 edition; exact scan day unspecified; original Shodan-based measurement. Reachability, not confirmed compromise. ^f1
- Figure 2 labels 63.66% "Non-patched", 9.44% "Patched", and 26.9% "Unknown" (p. 10; visually checked). Version-based status concerns earlier Table 1 vulnerabilities, not deployment of SIERRA:21 fixes. Same undated scan. ^f2
- The exposed AT-over-Telnet sample contains "2,849 devices" on port 2332; 90% EOL and 99% end-of-sale (pp. 10–11). Original interface-specific sample, not all AirLink routers. ^f3
- Researchers report "21 new vulnerabilities", 15 directly affecting analyzed routers (pp. 6–9, 14). ALEOS 4.17.0 and 4.9.9 supply applicable fixes (pp. 13–14). No subsequent installation rate is measured. As of December 6, 2023; original testing/release account. ^f4

## Views

- Forescout recommends restricting WAN management with "Private APN, VPN, or the ALEOS Trusted IP feature" (p. 14); no quantified effectiveness estimate. ^v1

## Summary

Component analysis finds both design problems and parsing bugs. Captive-portal exploitation has additional access/configuration prerequisites; exposed ACEmanager alone does not establish exploitability for every issue. The patch fractions and Telnet lifecycle fractions describe different populations.

## Key numbers

Figure 2, p. 10: 86,174; 63.66% / 9.44% / 26.9%. Table 4, pp. 10–11: 2,849.

## Methods and limits

No fleet-wide deployment denominator, utility ownership census, post-disclosure repair panel or confirmed-compromise count. The 26.9% unknown category precludes interpreting every device outside the patched category as proven vulnerable. WiGLE network counts on p. 5 are neither internet-exposed router counts nor unique infrastructure sites.

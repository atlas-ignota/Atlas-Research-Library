---
type: "source"
kind: "report"
title: "Nationwide Information Technology Hardware Inventory"
author: ["U.S. Postal Service Office of Inspector General"]
issued: "2016-07-19"
publisher: "U.S. Postal Service Office of Inspector General"
link: "https://www.uspsoig.gov/reports/audit-reports/nationwide-information-technology-hardware-inventory"
report-number: "IT-AR-16-009"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Nationwide Information Technology Hardware Inventory

**Provenance.** Original USPS OIG IT-AR-16-009 audit, found through primary inventory-completeness searches. Read the [official PDF](https://www.uspsoig.gov/sites/default/files/reports/2023-01/IT-AR-16-009.pdf), especially printed pp.4–6 and Appendix A pp.8–10. Publication date is on the cover, not the URL's later upload folder.

**Who is behind it.** Independent USPS Inspector General, checking network hardware records with scans and physical visits. Facilities were selected judgmentally; the favorable result concerns these sites and network-connected assets. Its prior Boston audit motivated this broader follow-up.

## Facts

- Auditors verified physical location for "674 of the 677 (99.6 percent) hardware assets" at fifteen selected facilities (p.4). Two active devices could not be physically located/typed; another lacked a label, which staff added during the audit. Original 2016 audit result. **This is location verification conditional on the sampled active assets, not recall of all installed devices.** ^f1
- Auditors used "on-site enumeration scans" with Nmap, February–April 2016, processed 1,945 records and selected 677 for physical checking (Appendix A, p.9). Staff accompanied walkthroughs, and results were compared with USPS inventory. Original scan-to-physical/record reconciliation method. ^f2
- The prior Boston audit had "49 of 182 active systems" physically unlocated at three sites (p.10, repeating [IT-AR-15-004](https://www.uspsoig.gov/reports/audit-reports/hardware-inventory-management-greater-boston-district)). That earlier full report was not read here; site selection differs, so the figures are not a controlled improvement estimate. ^f3

## Views

- USPS OIG considered the inventory accurate at the fifteen visited facilities and issued no recommendations (p.6). Reasoning is the high conditional match/location rate; the conclusion is scoped to the visited sites and connected hardware, not a validated census of dormant devices. ^v1

## Summary

This unusually positive inventory audit is useful because it documents how the check was performed. Auditors scanned the postal IT network, sampled detected assets and attempted to find them physically with local IT staff. Most could be reconciled. This addresses whether active devices can be associated with physical locations and administrative records.

The denominator is crucial. Devices not reached by the scan, offline equipment and dormant alternatives could be absent before the sampling began. Nor does physically finding a device establish what services it depends on. The fifteen sites span five of seven USPS areas and are not a random nationwide sample. The Northeast had been examined previously; the planned Southern-area work was omitted after satisfactory findings elsewhere (Appendix A). The note therefore retains both the result and its restricted scope.

## Key numbers

- 674/677 physical-location verification; fifteen facilities, 1,945 scan-derived records (^f1–^f2).
- January–July 2016 audit, February–April scanning (Appendix A). No per-site scan time or time-to-complete-inventory measure.

## Methods and limits

Judgmental facilities and a sample from network enumeration, followed by physical/record reconciliation. No independently complete installed-device universe, dependency-edge labels, discovery precision/recall, or offline-device recovery test. The summary rounds 674/677 to 99%; printed p.4 gives 99.6%, the figure retained here.

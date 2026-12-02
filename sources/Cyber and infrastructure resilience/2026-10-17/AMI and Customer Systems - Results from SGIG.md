---
type: "source"
kind: "report"
title: "Advanced Metering Infrastructure and Customer Systems: Results from the Smart Grid Investment Grant Program"
author: ["U.S. Department of Energy, Office of Electricity Delivery and Energy Reliability"]
issued: "2016-09"
publisher: "U.S. Department of Energy"
link: "https://www.energy.gov/sites/prod/files/2016/12/f34/AMI%20Summary%20Report_09-26-16.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Advanced Metering Infrastructure and Customer Systems: Results from the Smart Grid Investment Grant Program

**Provenance.** Read the official September 2016 report's deployment/method sections, remote-service section and Appendix C.2, pp.85–89. Cover title/date verified visually. All five C.2 table pages were rendered and visually checked because extracted table text misaligns cells. Found by searching DOE deployments for enabled remote-disconnect counts. AMI and Customer Systems - Results from SGIG - Full text

**Who is behind it.** DOE evaluates its own Smart Grid Investment Grant program using recipient-reported build and impact metrics. Original government program record, but the funded projects are a selected population and performance reporting varies by recipient. Utility incentives favor demonstrating program benefits.

## Facts

- The report covers 64 AMI utility projects and more than 16.3 million installed smart meters (§1.1, p.12); its remote-service finding explicitly distinguishes enablement: less than half of the “55 utilities that enabled remote connection/disconnection” enabled it on at least 90 percent of their meters (§2.1, p.19). As of this 2016 report's project reporting, not a 2016 national census; original recipient-reported program findings. ^f1
- Appendix C.2 separately records installed meters and “Remote Connect/Disconnect Enabled (#)”. CenterPoint: **2,130,737 installed / 2,038,499 enabled**; Central Maine Power: **622,380 / 576,394**; Black Hills Energy: **68,980 / 632** (p.85). As of report-specific project endpoints; original utility data compiled by DOE. Each row/column pairing was visually verified, not read from flattened extraction. ^f2
- Other verified pairs: NV Energy **1,202,248 / 1,107,933** (enabled cell: “1,107,933”) (p.87); Oklahoma Gas and Electric **818,415 / 736,178** (p.88); Tri-State Electric Membership **15,156 / 2,064** and Woodruff Electric Cooperative **14,949 / 14,949** (p.89). As of the 2016 compilation; original program data, not numbers reachable from one head-end. ^f3
- Our sum of the **55 nonblank enabled-count rows** is **10,834,263**, including Guam's “43,538”; excluding Guam gives **10,790,725** in states/DC (Appendix C.2 pp.85–89). As of the table's project endpoints; **Library calculation from a visual row transcription**, not a DOE-stated national total. Blank entries are unreported values, not independently established zeros. ^f4
- The head-end “sends operational commands” and carries meter communications (§1.1, pp.12–13). As of 2016; original architecture explanation. The report gives no enabled-switch count per head-end or measured simultaneous-command limit. ^f5

## Views

- DOE attributes customer-service and operating-cost benefits to integrating AMI, meter data management, customer information and billing systems (§2.1; §4.3). This is program evaluation and implementation guidance, not a claim that every installed meter has an enabled service switch. ^v1

## Summary

This report is an unusually useful historical inventory because it reports enabled functions separately from meter installations. Across the funded projects, remote-service capability was neither universal nor uniform. CenterPoint's enabled population was close to its installed population, whereas Black Hills reported only 632 enabled meters among 68,980 installed. Tri-State reported a smaller subset as well. These differences prevent treating the broader installed AMI total as a disconnectable total.

The 55 nonblank enabled rows add to about 10.8 million in this program. That calculation is a documented historical program subtotal. It excludes installations outside the program, does not establish present-day survival or enablement, and does not reveal whether each utility's meters share a head-end or security authority. DOE describes head-ends as intermediaries to other business and operational systems, but it does not measure synchronized switching behavior or safe command rates.

## Key numbers

- 64 AMI utility projects; 55 report remote connection/disconnection enablement (pp.12,19; Appendix C.2).
- Our state/DC enabled-count subtotal: 10,790,725 (Appendix C.2); do not relabel as a national current count.
- See Facts for visually verified utility row pairs and page references.

## Methods and limits

- Recipient-reported program metrics with varying endpoints and definitions; the report's methods/limitations do not make this a representative national sample.
- Full-text table extraction is flattened. The source-note row pairs and recorded visual transcription were checked against PDF images; other extracted cells should be checked against the PDF before use.
- Does not distinguish hardware capability, utility enablement policy, current connectivity, common authorization scope or instantaneous reachable MW. No grid-impact experiment or malicious incident.

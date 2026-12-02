---
type: "source"
kind: "report"
title: "In the Matter of Intercontinental Exchange Inc., Archipelago Trading Services, Inc., New York Stock Exchange LLC, NYSE American LLC, NYSE Arca, Inc., ICE Clear Credit LLC, ICE Clear Europe Ltd., NYSE Chicago, Inc., NYSE National, Inc., and Securities Industry Automation Corporation: Order Instituting Cease-and-Desist Proceedings Pursuant to Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2024-05-22"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2024/34-100206.pdf"
report-number: "34-100206; File 3-21947"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Cyber incident notification clocks and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of Intercontinental Exchange Inc., Archipelago Trading Services, Inc., New York Stock Exchange LLC, NYSE American LLC, NYSE Arca, Inc., ICE Clear Credit LLC, ICE Clear Europe Ltd., NYSE Chicago, Inc., NYSE National, Inc., and Securities Industry Automation Corporation: Order Instituting Cease-and-Desist Proceedings Pursuant to Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order

**Provenance.** Original SEC settlement order, read in its incident narrative, escalation-policy findings and sanctions. Found through SCI enforcement searches. The [SEC press release](https://www.sec.gov/newsroom/press-releases/2024-63) and [[Peirce and Uyeda - 2024 ICE penalty dissent]] are related accounts, not additional intrusions.

**Who is behind it.** SEC enforcement findings accepted in settlement without admitting or denying apart from jurisdiction. Parent ICE supplied group information-security services; nine subsidiaries were SCI entities. Commissioner objections concern penalty calibration and collaboration, not denial that the notification rules were violated.

## Facts
- ICE confirmed malicious code on an indirect SCI-system VPN device on “April 16, 2021” (p. 8, ¶32). Original settlement finding published 2024; one intrusion affecting shared infrastructure, not nine separate outages. ^f1
- ICE subsidiary legal/compliance personnel were not informed until “April 20, 2021” (p. 9, ¶35), when subsidiaries classified the intrusion as de minimis and logged it for quarterly reporting (¶36). Original escalation/classification findings, separate from technical discovery. ^f2
- “On April 22, 2021, Commission staff independently contacted ICE” about the vulnerability; subsidiary personnel then supplied information (p. 9, ¶37). The order finds immediate and 24-hour notifications were missing (¶38). As found May 2024; original finding of delayed regulator notice, not a count of market outages. ^f3
- The investigation found exfiltrated VPN configuration/user metadata but “no evidence of an established unauthorized VPN session or penetration into the ICE network environment” (p. 9, ¶34). As investigated April 2021 and recorded 2024; original finding. The order does not establish a service outage. ^f4
- The order imposed “$10,000,000” on parent ICE for causing the subsidiaries' reporting violations (p. 10, IV.B), with cease-and-desist relief. As ordered May 22, 2024; original sanction for notification failures. ^f5

## Views
- The SEC reasons that prompt notifications give it information needed for market-wide oversight, and identifies a mismatch between the group's severity-based email alerts and subsidiaries' SCI duties (pp. 3–4, ¶¶9–11). It does not estimate prevented harm or a general reporting-failure rate. ^v1

## Summary
The incident shows how group-level security response and legal notification can diverge. Security personnel confirmed a compromised VPN device on April 16, but subsidiary compliance personnel responsible for regulatory filings did not learn of it until April 20. Severity-based escalation procedures notified some parent executives while failing to promptly involve the legal/compliance stakeholders of the regulated subsidiaries.

Subsidiaries eventually classified the intrusion as de minimis, but that later determination did not erase notification duties arising before it. SEC staff independently contacted ICE on April 22. The case therefore supplies a concrete detected-notification-failure chronology, distinct from ordinary reported SCI events.

The underlying device supported nine SCI subsidiaries. The order is not evidence of nine independent attacks, nine outages, or penetration of the core ICE network. The penalty was imposed on the parent for causing the reporting breaches. Read the commissioner dissent for the separate policy disagreement over the amount.

## Key numbers
- April 16 confirmation; April 20 subsidiary compliance notice/classification; April 22 SEC outreach.
- Nine SCI subsidiaries, one intrusion; $10 million parent penalty.

## Methods and limits
Primary settlement order, with no admissions apart from jurisdiction. The de minimis timing issue is not equivalent to abolishing the exception. No outage reduction or general event-reporting completeness estimate is provided.

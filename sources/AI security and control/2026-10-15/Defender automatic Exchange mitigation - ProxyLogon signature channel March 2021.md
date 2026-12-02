---
type: source
kind: post
title: "Automatic on-premises Exchange Server mitigation now in Microsoft Defender Antivirus"
author: ["Microsoft 365 Defender Team"]
issued: 2021-03-18
publisher: "Microsoft Security Blog"
link: "https://www.microsoft.com/en-us/security/blog/2021/03/18/automatic-on-premises-exchange-server-mitigation-now-in-microsoft-defender-antivirus/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Emergency provider interventions and customer authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Automatic on-premises Exchange Server mitigation now in Microsoft Defender Antivirus

**Provenance.** Read the original Microsoft post and FAQ through fetch-source. Found via EEMS launch history; distinguishes the actual March emergency from the later September service.

**Who is behind it.** Microsoft's own security product team describes its own mitigation. No independent penetration or rollout measurement is included.

## Facts
- Defender Antivirus and System Center Endpoint Protection would "automatically mitigate CVE-2021-26855" on vulnerable Exchange servers carrying the product (opening account). As of 2021-03-18; original provider announcement. ^f1
- Customers using automatic definition updates, the "default setting", needed no further action; customers managing updates had to select and deploy build 1.333.747.0 or newer (FAQ). As of publication; original instructions. ^f2
- The mitigation applied "once per machine" when the security-intelligence update was first deployed; "cloud protection" was not required (FAQ). As of publication; original specification. ^f3

## Views
- Microsoft recommends the full Exchange security update because this interim action breaks only one part of the attack chain (FAQ). It offers guidance for security partners to make similar mitigations available. Confidence unquantified. ^v1

## Summary
Microsoft used an existing endpoint security-intelligence channel to reach vulnerable customer-owned Exchange installations. The provider selected the new mitigation; endpoint eligibility and the customer's definition-update configuration determined its execution. For centrally managed definitions, the customer retained a deployment gate. For default automatic definitions, no fresh incident-specific approval is described.

This is closer to pushing a classifier or threat signature into an existing AI-defense agent than taking over an arbitrary customer's server. It still performs an automatic mitigation on the customer's system, and the public post does not disclose the contractual clause relied upon. Neither the exact change to server configuration nor deployment percentiles are specified here. Publication of the new detection build is not evidence that all servers received it that day.

## Key numbers
- Security-intelligence build 1.333.747.0 or newer; once-per-machine application (f2–f3).
- No hours-to-coverage or customer count in this source.

## Methods and limits
Provider announcement and operational FAQ. Not evidence of consent by a particular organization, removal of existing web shells, or complete remediation of all Exchange vulnerabilities.

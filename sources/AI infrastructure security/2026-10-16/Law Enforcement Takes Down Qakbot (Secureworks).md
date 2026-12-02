---
type: "source"
kind: "post"
title: "Law Enforcement Takes Down Qakbot"
author: ["Secureworks Counter Threat Unit Research Team"]
issued: "2023-08-29"
publisher: "Secureworks; currently hosted by Sophos"
link: "https://www.sophos.com/en-us/blog/law-enforcement-takes-down-qakbot"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Law Enforcement Takes Down Qakbot

**Provenance.** Original CTU technical observation, reached through Shadowserver's link to Secureworks. The original URL https://www.secureworks.com/blog/law-enforcement-takes-down-qakbot now redirects to Sophos. Read the actual fetched article; original publication date comes from its Article JSON-LD, not the later site migration.

**Who is behind it.** Secureworks malware researchers with backend visibility; a security vendor with commercial and reputational incentives. Independent of the FBI's own testing, but not a disclosed representative endpoint audit.

## Facts

- CTU observed distribution at "23:27 UTC on August 25" (opening technical paragraph, 2023). Its analysis identifies a DLL that generates Qakbot's local named pipe and sends a shutdown command. Original researcher observation as of August 29, 2023. ^f1
- The named-pipe command is "QPCMD_BOT_SHUTDOWN"; the analyzed code sets a global variable and exits the Qakbot process (Figures 1–3 and adjacent text). CTU explains that this bypasses Qakbot's shutdown-triggered persistence. Original reverse engineering as of August 29, 2023. ^f2
- CTU separately saw the backend "had stopped responding" as the DLL arrived and some infrastructure was replaced (penultimate paragraph). Original infrastructure observation as of August 29, 2023; disappearance of infrastructure is not a host-clean count. ^f3

## Views

- CTU expects the effort to reduce infections and hinder reacquisition, reasoning from termination logic and backend changes. No numerical confidence or coverage fraction is given. ^v1

## Summary

This is the strongest independent technical check read for the Qakbot uninstaller. Researchers observed delivery and described how the payload uses an existing interprocess control mechanism to stop Qakbot cleanly. The malware normally installs persistence when it detects user-initiated shutdown; the analyzed termination path avoids that trigger. This supports the expectation that the stopped instance will remain absent after reboot.

The team also saw backend changes consistent with takeover and noted that the replacement infrastructure required signed messages. Their observation supplies evidence independent of the FBI's assertion that its code was carefully tested. It does not establish how many victim machines received and executed the DLL, whether all relevant variants behaved identically, or whether legitimate applications remained healthy on each production machine. The article gives no host sample count, matched infection/cleanup population, field failure rate or reboot-validation dataset. The result should be used as a mechanism check and an observation of deployment, rather than as a universal service-preservation guarantee.

## Key numbers

- Delivery observed at 23:27 UTC, August 25, 2023 (^f1).
- No confirmed-clean numerator, denominator or functional regression rate reported.

## Methods and limits

Researchers reverse-engineered the DLL and Qakbot's pipe-handler logic, and monitored backend infrastructure. Figures show code behavior rather than a table of production outcomes. Publication date verified from page metadata as 2023-08-29.

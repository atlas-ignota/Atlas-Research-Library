---
type: "source"
kind: "report"
title: "The State of IT Security in Germany in 2021"
author: ["Federal Office for Information Security (BSI)"]
issued: "2021"
publisher: "Federal Office for Information Security (BSI)"
link: "https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/Securitysituation/IT-Security-Situation-in-Germany-2021.pdf?__blob=publicationFile&v=5"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "BSI-LB21/510e"
status: "unreviewed"
standing: "noncanonical"
---

# The State of IT Security in Germany in 2021

**Provenance.** Official annual report, found through Emotet citation searches. Scoped reading: printed pp.20–22 and legal notice; no claim to have read the whole report. Edition updated September 2021, article number BSI-LB21/510e.

**Who is behind it.** German national cybersecurity agency and recipient/forwarder of BKA evidence logs. Primary on its notification chain, operationally adjacent to the removal, not independent evaluation of BKA code.

## Facts

- Modified binary replaced C2 settings so infected systems contacted BKA sinkholes, "recording the timestamps, IP addresses and Windows computer names" (p.22, Emotet Takedown response). Original official description as of September 2021; contact evidence, not completed-deletion receipts. ^f1
- BKA logs passed to BSI; CERT-Bund forwarded German records to responsible networks/ISPs and foreign records to national CERTs (p.22). Exact routing anchor: "respective national CERTs". Original channel account as of September 2021; no downstream receipt count. ^f2
- Report states automatic uninstall occurred "on 25 April 2021" with three months available beforehand for notification; other installed malware remained active (p.22). Original operator-adjacent account as of September 2021. The [[Cleaning up after Emotet - uninstaller bug (Malwarebytes)|independent sample analysis]] shows why this wording does not certify every artifact was deleted. ^f3

## Views

- BSI stresses prompt local sanitization because secondary payloads remain after Emotet neutralization (p.22). This is recovery advice, not a measured incidence of collateral damage. ^v1

## Summary

The report connects the international technical intervention to national notification operations. Replacement code changed Emotet's contact parameters and produced timestamp, address and Windows-name evidence on police sinkholes. BKA supplied those logs to BSI, which routed them to network providers and foreign national teams. This is a concrete record of which organizations had to handle affected-machine data after the takedown.

It describes the April uninstall as automatic and gives the preceding notification window, but supplies no uninstall acknowledgement protocol, stable endpoint denominator or field service-integrity measurement. Its sinkhole-count discussion warns that invisible infections are excluded. Large stolen-credential databases elsewhere in this passage measure records and online accounts, not cleaned computers.

The useful evidence is an exercised collection-and-notification chain requiring several institutions. Its public success language remains separate from independent code analysis and endpoint proof. The modified binary could neutralize one component while other malware and stolen credentials required local action. Nothing in the scoped reading establishes that every notified owner received the message, ran a scanner or completed recovery; those would require downstream records.

## Key numbers

- April 25, 2021 stated uninstall; three preceding months available for notification (p.22, ^f3).
- No confirmed-clean numerator, matched infected denominator, notice receipt rate or collateral-error rate in the sections read.

## Methods and limits

Official retrospective account using BKA logs and BSI operations, not independent host scans. Only relevant pages and publication data read. Counts of credentials, accounts and address observations cannot substitute for machine-removal outcomes.

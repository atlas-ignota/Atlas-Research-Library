---
type: "source"
kind: "report"
title: "Project Fontana - Ondersteuning bij ransomware"
author: ["Dijkstra, Mattijs","van Dantzig, Maarten"]
issued: "2020-02-05"
publisher: "Fox-IT B.V."
link: "https://www.maastrichtuniversity.nl/file/foxitrapportreactieuniversiteitmaastrichtnl10-02pdf"
report-number: "190346"
accessed: "2026-11-04"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Project Fontana - Ondersteuning bij ransomware

**Provenance.** Imported from dot escher 2026-11-04/Project Fontana - Recovery Gates and Fragmented Authority.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://www.maastrichtuniversity.nl/file/foxitrapportreactieuniversiteitmaastrichtnl10-02pdf).

**Who is behind it.** Fox-IT is the commissioned incident responder. Maastricht University publicly released its report with the university response; this is not an independent certification.

## Facts

- The source states "buiten het mandaat van ICTS" (Fox-ITp.8). Some connected infrastructure was outside ICTS's mandate, and central inventory size was unclear to Fox-IT. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "maar deze niet blokkeert." (Fox-ITp.24). McAfee recorded malicious scripts in Windows Event Log but did not block in Observer mode; page 33 separately notes missing offline backups/recovery plan. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Logged detection, escalation testing, repair advice and completed recovery are separate evidence states; this report should not be read as proof of eradication. ^v1

## Summary

Fox-IT's commissioned report documents the Maastricht University ransomware response and underlying control gaps. Some connected infrastructure sat outside central ICTS authority, and the central inventory size was unclear during investigation. McAfee Observer mode recorded malicious script execution without blocking; central alerts did not provide proactive intervention. The report separately describes restoration gates, endpoint/network monitoring advice and a simulation-tested escalation path. It also found no ready data-recovery plan or available offline backups at incident time. Recommendations and partial sensor coverage should not be equated with completed restoration or eradication. This check reads the Dutch forensic report within a larger university response PDF; translations are analytical paraphrases.

## Methods and limits

Selected primary passages checked, no independent event validation or replication.

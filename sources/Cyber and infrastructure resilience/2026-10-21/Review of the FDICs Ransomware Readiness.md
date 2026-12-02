---
type: source
kind: report
title: "Review of the FDIC’s Ransomware Readiness"
author: ["Federal Deposit Insurance Corporation, Office of Inspector General"]
issued: 2024-03-20
publisher: "Federal Deposit Insurance Corporation, Office of Inspector General"
link: "https://www.fdicoig.gov/reports-publications/audits-and-evaluations/review-fdics-ransomware-readiness"
report-number: "REV-24-01"
edition: "Public redacted report, cover March 2024; official recommendation status as of October 1, 2026"
accessed: 2026-10-21
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Identity-system recovery and trusted backup state", "Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Review of the FDIC’s Ransomware Readiness

## Provenance
Imported from the dot escher October 21 draft. Read the public [redacted original report](https://fdicoig.gov/sites/default/files/reports/2024-05/REV-24-01%20-%20Review%20of%20the%20FDIC%27s%20Ransomware%20Readiness_Redacted%20Sanitized%20Final_0_Remediated.pdf), selected findings/methods and official report/status pages. The publisher lists March 20, 2024; the cover gives March 2024. No DOI or arXiv identifier identified; bibliography comes from those original records.

## Who is behind it
The FDIC Office of Inspector General provides institutional oversight separate from the operating management whose readiness it reviews. Its evidence includes internal documents, interviews, surveys and exercise records; this is stronger access than public commentary but not an observed destructive recovery trial. Management's redundancy and disruption explanations are interested statements. Redactions constrain what outside readers can assess.

## Facts
- The OIG reports that the FDIC "did not test its ability to restore Active Directory" from a backup during annual recovery exercises (printed p. 10). It instead cut a connection to one controller and checked whether applications could connect to other controllers. As reported March 2024; original OIG finding based on agency evidence, not an independently reproduced test. ^f1
- Recommendation 4 permits analysis of viable restoration-test alternatives or senior management to "formally accept the risk" of not testing backups (printed p. 11). As issued March 20, 2024; original recommendation text. Risk acceptance is one permitted disposition, not an observed successful restoration. ^f2
- The [official status list](https://www.fdicoig.gov/unimplemented-recommendations), headed "Status of Unimplemented Recommendations as of October 1, 2026", still lists this report's recommendation 4. Its introduction includes completed action awaiting documentation or OIG review and warns of later closures. As of the list's October 1 date, accessed October 21, 2026; original OIG administrative status. This does not establish a failed technical retest or unchanged underlying capability. ^f3
- The review's procedures included exercise-result review for "2020 – 2022" (printed p. 21). Fieldwork ran "from March 2023 through January 2024"; prevention/detection and a comprehensive incident-response review were excluded (printed p. 20). As reported March 2024; original methods disclosure. ^f4

## Views
- FDIC CIOO officials argued that redundant controllers made full backup restoration unnecessary and that such testing would be disruptive and affect recovery objectives. The OIG responds that this does not address compromise of Active Directory itself and suggests examining alternatives such as an isolated restoration environment (printed p. 10). Neither position supplies a completed restoration outcome. ^v1
- The OIG's overall assessment is that the FDIC had an adequate ransomware-response process within the five reviewed control areas, while identifying backup, continuity and other improvements (Executive Summary; printed p. 7). The specific testing gap should be read alongside that overall scope and conclusion. ^v2

## Summary
This oversight report examines the FDIC's process for responding to ransomware. It assesses policy, playbooks, backup and recovery, crisis communication, staffing and third-party support. Its overall process assessment is favorable, but it identifies several shortcomings rather than treating policy coverage as complete readiness.

The important recovery finding concerns what the annual exercise actually tested. Disconnecting one domain controller and confirming access through others demonstrates an availability path. It does not exercise reconstruction from Active Directory backups (f1). Management considered the redundancy sufficient and full restoration disruptive; the OIG identifies compromise of the directory itself as a different case. Its fourth recommendation therefore calls for evaluating viable testing alternatives or formally accepting the risk (f2). The latter is an administrative decision, not an equivalent recovery demonstration.

The evidence is historically bounded. The review examined 2020–2022 exercise results during fieldwork ending January 2024 (f4). The official October 1, 2026 status listing still includes recommendation 4, but that listing explicitly allows incomplete documentation, ongoing review and later closure (f3). It cannot establish that no technical improvement has occurred.

The source is particularly useful for distinguishing several endpoints that are often conflated: creating backups, failing over between replicas, analyzing a restoration method, accepting a residual risk and demonstrating successful recovery. It provides no measured restoration duration or independently validated current recovery capability. Public redaction and the absence of underlying exercise artifacts limit outside verification.

## Key numbers
- Exercise records reviewed: 2020–2022; fieldwork March 2023–January 2024 (printed pp. 20–21; f4).
- Recommendation 4 remains on the October 1, 2026 unimplemented list; status is conditional as described in f3.

## Methods and limits
Read Executive Summary and selected findings, printed pp. 10–11, methods pp. 20–25 and current publisher/status records. No raw exercise logs, destructive recovery test or independent replication. The full-text archive preserves the entire public redacted PDF; archiving other sections does not mean every claim or cited work was checked. No identifier-based retraction check was possible.


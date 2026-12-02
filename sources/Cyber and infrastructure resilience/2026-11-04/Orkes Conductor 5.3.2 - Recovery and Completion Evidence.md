---
type: "source"
kind: "webpage"
title: "Orkes Conductor5.3.2"
author: ["Kingsbury, Kyle"]
issued: "2026-10-20"
publisher: "Jepsen"
link: "https://jepsen.io/analyses/orkes-conductor-5.3.2"
accessed: "2026-11-04"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Orkes Conductor5.3.2

**Provenance.** Imported from dot escher 2026-11-04/Orkes Conductor 5.3.2 - Recovery and Completion Evidence.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://jepsen.io/analyses/orkes-conductor-5.3.2).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "Neither waiting nor restarting the nodes" (§3.7 Abandoned Workflows). Did not cause reexecution of abandoned workflows after fault; worker records separate from orchestration status. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "completed but never executed" (§3.9 Completed, Unexecuted Workflows). One5.5.0-rc2 test finds3 such workflows; limited tested workflows/version/failure modes. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Orkes funded the work, a relevant conflict disclosed by Jepsen, and the selected workloads do not establish production-wide failure rates or general correctness. ^v1

## Summary

Jepsen tests Orkes Conductor under process and network faults using worker-side execution records rather than trusting orchestration status alone. It reports abandoned workflows that did not reexecute after waiting or node restarts, and a later tested release candidate with three workflows marked completed despite no worker execution. The analysis therefore supplies a bounded example in which a queue or workflow-state label does not prove intended work occurred. Testing extended through5.5.0-rc2, while later5.5.6 fixes were reported without being tested in this analysis. Orkes funded the work, a relevant conflict disclosed by Jepsen, and the selected workloads do not establish production-wide failure rates or general correctness.

## Methods and limits

Read funding disclosure, targeted failure sections and version-testing limit; no test-code/log rerun or ethics-page independent read in this pass.

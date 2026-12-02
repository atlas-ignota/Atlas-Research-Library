---
type: "source"
kind: "report"
title: "Auditor-General’s Report on the Annual Financial Report of the State of Victoria: 2017–18"
author: ["Victorian Auditor-General’s Office"]
issued: "2018-10"
publisher: "Victorian Auditor-General’s Office"
link: "https://www.audit.vic.gov.au/sites/default/files/2018-10/20181023-AFR-2017-18.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Auditor-General’s Report on the Annual Financial Report of the State of Victoria: 2017–18

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/State of Victoria 2017-18 - Recovery Test Lost Supporting Documents.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Independent assurance report to Parliament2018–19:13; letter signed24Oct2018.

**Who is behind it.** Independent state auditor reporting to Parliament; case-study audit finding.

## Facts

- A disaster recovery exercise restored the database but lost 39,608 supporting documents. Exact excerpt: "39 608 documents supporting financial delegation approvals" (Figure4C,printed p35). As of 2018-10report. Original author/operator result; not independently replicated here. ^f1
- Auditor attributes loss to a storage replication software bug; daily/weekly backups failed since November 2017; approximately 50% of documents recovered by report. Exact excerpt: "daily and weekly backups had not been operating since November 2017" (Figure4C,printed p35). As of 2018-10report. Original author/operator result; not independently replicated here. ^f2

## Views

- The Victorian Auditor-General uses the recovery-test episode as an example of control deficiencies. Restoring a database did not establish preservation of every supporting record. ^v1

## Summary

A case study in the state financial-report audit describes a recovery test that restored a database but lost supporting documents for financial delegations. The backup failure had persisted for months, so the test exposed a gap between apparent database recovery and the availability of associated evidence. These are document-loss findings, not a direct measure of service outage or a general failure rate for disaster recovery. The audit’s selected case is useful because it records what an exercise uncovered beyond the main database. It does not isolate the causal effect of exercising, establish performance at other departments or show a completed independent remediation retest. This import read the case-study prose and nearby context rather than the entire long financial report. The note retains a month-level issue date because the signed letter and URL imply different days.

## Key numbers

- A disaster recovery exercise restored the database but lost 39,608 supporting documents. (see [[#^f1]]).
- Auditor attributes loss to a storage replication software bug; daily/weekly backups failed since November 2017; approximately 50% of documents recovered by report. (see [[#^f2]]).

## Methods and limits

Header/letter and Figure4C plus nearby IT deficiency context; not entire111-page report. Original prose rather than flattened numerical table. No remediation retest independently shown.

## Source and versions

- https://www.audit.vic.gov.au/sites/default/files/2018-10/20181023-AFR-2017-18.pdf

---
type: source
kind: report
title: "Evaluation of the Social Security Administration's Back-up and Recovery Testing of Its Automated Systems"
author: ["Social Security Administration, Office of the Inspector General, Office of Audit"]
issued: 1997-09-24
publisher: "Social Security Administration, Office of the Inspector General"
link: "https://oig-files.ssa.gov/audits/full/html/97-12014.html"
report-number: "A-13-97-12014"
accessed: 2026-10-20
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery testing and backup integrity"]
found-by: "codex-1; dot escher draft"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluation of the Social Security Administration's Back-up and Recovery Testing of Its Automated Systems

**Provenance.** Imported a dot draft after checking the original agency HTML through the web tool, including Results of Review, methodology and comments. Shell fetches of both the draft's oig-html.ssa.gov address and the oig-files.ssa.gov edition failed DNS resolution; browser retrieval of the latter succeeded. The HTML supplies section locators rather than reliable printed pages. Appendix B is referred to but absent from the served text.

**Who is behind it.** SSA's Office of Inspector General independently oversees the operator within the same agency. Auditors observed the exercise, interviewed personnel and reviewed earlier test records (Scope and Methodology). This is historical oversight, not an experiment or evidence of present SSA readiness.

## Facts

- OIG observed the COMDISCO exercise running from "February 28" through "March 2, 1997". The team re-established processing and network environments but was "unable to complete" online and batch application testing (Scope and Methodology; Results of Review, opening). Original audit observation, reported September 24, 1997. ^f1
- After four exercises beginning in December 1993, "only 6 of the 12 critical workload areas have been tested" (Results, Only 6 of the 12 Critical Workload Areas Have Been Tested to Date at COMDISCO). The following sentence distinguishes tested areas from those totally successful. Original audit of coverage, as of March 1997. ^f2
- OIG found "no documented performance standards" for evaluating stress-test results; profiles excluded database-update transactions and differed from ordinary production workload (Results, No Documented Performance Standards Exist to Measure Stress Test Results). Transaction-throughput figures there were supplied by officials, rather than established as like-for-like benchmarks. Original assessment, same report. ^f3

## Views

- OIG recommends additional preparation time, a master application-testing schedule, performance standards, compatibility fixes and better backup-tape selection. Its expectation that more time would improve results is an audit judgment, not a demonstrated remedy (Conclusion and Recommendations). ^v1
- SSA agrees and reports corrective actions underway; the text does not verify their completion (SSA Comments). ^v2

## Summary

The audit separates recovery of the underlying computing environment from completion of the applications needed to deliver services. In the observed exercise the first milestone was reached while online and batch tests remained incomplete. Reviewing several exercises also revealed incomplete coverage of critical workload areas. A history of tests therefore did not establish that all required workloads had worked.

The stress-test evidence had a separate validity problem. Without documented acceptance standards and a representative transaction mix, the auditors could not interpret whether reported throughput would be adequate during a disaster. Database-update transactions were omitted, and the production comparison used a different mix. The report recommends improvements and records agreement, while leaving verified implementation and subsequent performance unresolved.

## Key numbers

- Observed exercise: February 28–March 2, 1997 (Scope and Methodology).
- Coverage across four exercises: 6 of 12 critical workload areas tested; testing does not imply success (Results, workload-coverage subsection).

## Methods and limits

No underlying test files, complete Appendix B response or later closure record was obtained. The official HTML was read; no technical replication or current readiness assessment was performed. No throughput ratio is calculated from unlike transaction mixes.

## Editions

- [oig-files.ssa.gov HTML read](https://oig-files.ssa.gov/audits/full/html/97-12014.html).
- [oig-html.ssa.gov address supplied by the draft](https://oig-html.ssa.gov/audits/full/html/97-12014.html), same report; shell download unavailable. One source note covers both routes.

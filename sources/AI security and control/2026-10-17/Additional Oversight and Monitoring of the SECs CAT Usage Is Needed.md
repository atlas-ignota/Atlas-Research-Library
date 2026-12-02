---
type: "source"
kind: "report"
title: "Additional Oversight and Monitoring of the SEC’s CAT Usage Is Needed"
author: ["U.S. Securities and Exchange Commission Office of Inspector General"]
issued: 2025-03-31
publisher: "SEC Office of Inspector General"
link: "https://www.sec.gov/files/additional-oversight-monitoring-secs-cat-usage-needed-rpt-585.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Consolidated audit trails and financial incident reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "585"
status: "unreviewed"
standing: "noncanonical"
---

# Additional Oversight and Monitoring of the SEC’s CAT Usage Is Needed

**Provenance.** Public redacted OIG Report 585, read in helper text, including scope and background appendices. The cover expressly identifies this as a version redacted for public release; no redactions were reconstructed. The posted edition later appends FINRA's April 30, 2025 clarification.

**Who is behind it.** SEC inspector general, institutionally separate from the audited offices. The audit evaluates SEC handling after access, not the security of the FINRA CAT repository. Its statement about no known misuse partly relies on SEC management; that is not proof of no misuse.

## Facts
- As of July 2024, "226 SEC users had access to the transaction data; 97 of those users could also access customer data" (p.1). Original audit finding, not a count of all regulators/SRO users. ^f1
- The audit examined controls "between January 2023 and August 2024" (p.2), including access, extraction/sharing and logs. Original scope. Transaction and customer records were stored separately; SEC classified CAT among its highest-risk datasets (p.1). ^f2
- The agency lacked measures to "proactively detect and prevent the external release of CAT data" and did not "regularly monitor the policy-based safeguards to ensure user compliance" (p.3). Original audit finding during that scope; some additional details are redacted. ^f3
- In "September 2024" the SEC implemented automated zero-trust controls (p.3). Separately, the Office of the Chief Data Officer reported "no evidence of unauthorized disclosures or misuse" in the reviewed period (p.3). The first is an implementation event; the second is management's absence-of-evidence claim repeated by OIG. ^f4
- The report identifies CAT use in the "December 2022" Billimek/Williams front-running case and the 2021 "GameStop" report (p.15). These repeat [SEC's original enforcement release](https://www.sec.gov/newsroom/press-releases/2022-228) and agency statements; see the separately read [[Equity and Options Market Structure Conditions in Early 2021]] for actual reconstruction methods. ^f5

## Views
- OIG recommends defined technical safeguards, periodic usage reviews, more frequent authorization checks and monitoring of policy controls. Management concurred with all five recommendations; acceptance is not verified implementation or closure (executive summary; pp.7–9). ^v1

## Summary
The audit shows that giving investigators access to a shared evidence system creates a second governance task: controlling downloaded copies, preventing external disclosure and reviewing the investigators' own use. Policy safeguards supported access, sharing and extraction, but the SEC had not maintained sufficient proactive technical controls and regular compliance monitoring during the audit window. Subsequent zero-trust controls reduced risk, while OIG still sought clearer responsibilities and review processes.

Operational usefulness appears in the background: Enforcement, examinations and other divisions use CAT for investigations, market analysis and risk assessment. Earlier interim rules restricted extraction and broader sharing, which divisions said impaired mission use; later policies broadened access. These are evidence-access tradeoffs, not simply a question of recording everything at the source.

The report is especially useful for separating a privacy concern from an observed breach. It documents concrete control weaknesses and management's statement of no discovered misuse. It does not measure attack success probability or investigation speed. Cost/funding is outside its stated scope.

## Key numbers
- 226 authorized transaction users, 97 with customer access as of July 2024; audit January 2023–August 2024 (f1–f2).
- Five recommendations, all accepted but not thereby verified complete (v1).

## Methods and limits
Staff interviews, authorization/training records, extraction logs and control review. Public redactions limit technical detail. The audit concerns the SEC environment, not FINRA CAT's entire system, and does not establish a before/after investigative-duration effect.

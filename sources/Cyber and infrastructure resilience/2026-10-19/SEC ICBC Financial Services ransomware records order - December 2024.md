---
type: "source"
kind: "judgment"
title: "In the Matter of Industrial and Commercial Bank of China Financial Services LLC - Order Instituting Administrative and Cease-and-Desist Proceedings, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order"
author: ["United States Securities and Exchange Commission"]
issued: "2024-12-02"
publisher: "United States Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2024/34-101794.pdf"
report-number: "Exchange Act Release 101794; Administrative Proceeding 3-22335"
accessed: "2026-10-19"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Payment and settlement infrastructure outages and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of Industrial and Commercial Bank of China Financial Services LLC - Order Instituting Administrative and Cease-and-Desist Proceedings, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order

**Provenance.** Original five-page SEC settled administrative order, found by following November 2023 ICBC reporting forward into regulatory proceedings. Read the entire helper PDF text. Full text: SEC ICBC Financial Services ransomware records order - December 2024 - Full text.

**Who is behind it.** SEC, based on its proceeding and ICBC Financial Services' settlement offer. The respondent accepted the order without admitting or denying findings, except jurisdiction (section II, p. 1). This is an authoritative settled regulatory finding, not a contested judicial determination or a published forensic root-cause report.

## Facts

- ICBC discovered encrypted computer systems and data on "November 8, 2023"; it terminated clearing-firm/agent connections, impeding trading (paragraph 2, p. 2). Original regulatory findings as of 2 December 2024; the order provides no time of day. ^f1
- The SEC's defined violation period runs through "March 1, 2024", starting 8 November 2023 (Summary, p. 2). During that period records were not current and customer securities confirmations were not sent as required. This is the defined records/confirmations period, not a claim that all trading or settlement was continuously offline until March. ^f2
- Fixed-income/repurchase records were manually updated using an "offline spreadsheet", but some information remained incomplete or inaccurate for a period (paragraph 4, pp. 2-3). Original findings as of 2 December 2024; continued manual activity did not establish full data recovery. ^f3
- ICBC also had to recreate missing equities trades and produced reserve and net-capital computations from incomplete or inaccurate records (paragraphs 5-8, p. 3); confirmations were missing for "a period of time" (paragraph 8). Original findings as of 2 December 2024; the order does not assign a separate exact endpoint to each affected function. ^f4
- The firm downscaled operations, secured funding and helped clients find "alternative clearing firms" (paragraph 12, p. 4). As of the response documented in December 2024; original SEC findings. The order does not quantify unsettled Treasury trades or the capital injection. ^f5
- ICBC was censured and ordered to cease and desist; the SEC did not impose a "civil penalty" in light of cooperation/remediation (paragraph 15 and section IV, p. 5). As of 2 December 2024; original disposition, distinct from a finding that no violation occurred. ^f6

## Views

- The SEC says the violations partly indicated inadequate preparation for a severe cyber incident (Summary, p. 2). It records remediation including a CISO, additional cyber resources, end-of-life infrastructure review, updated incident response, recurring audits and testing (paragraph 14, pp. 4-5). No quantified confidence or validation results are supplied. ^v1

## Summary

The order documents the long tail of a cyber disruption at a broker-dealer that participated in market clearing. Encryption blocked systems and records, and isolation from clearing firms impeded trading. The subsequent problem was broader than recovering a working connection: fixed-income and equities records, customer reserves, net-capital computations and trade confirmations were incomplete, inaccurate or inaccessible for different periods. Manual spreadsheets and trade reconstruction supported continued activity while leaving regulatory-record requirements unmet.

The SEC defines a November-to-March period for its books-and-records and confirmation findings. That should not be repurposed as a four-month Treasury settlement outage. Conversely, a contemporaneous statement that some Treasury or repo trades were cleared would not establish complete restoration of reliable transaction records. The source is particularly valuable for separating these endpoints. It also documents containment, client migration and funding responses without giving a dollar total or a precise reconnect time.

**Two-hour result:** this order cannot establish whether any specified critical settlement service resumed within two hours: it lacks time-of-day endpoints and the relevant service definition. It establishes a continuing record-integrity/confirmation problem and no two-hour recovery demonstration. ICBC Financial Services is identified as a registered broker-dealer (paragraph 1), so the FMI-level objective should not be assigned to it automatically as a formal legal breach.

## Key numbers

- Incident discovered 8 November 2023; defined records/confirmations violation period 8 November 2023-1 March 2024: p. 2.
- Disposition 2 December 2024: censure and cease-and-desist order, no civil penalty imposed: pp. 1, 5.

## Methods and limits

- Settled administrative findings with no admission/denial; no disclosed initial-access vector, named ransomware operator, exact reconnect time, or loss/transaction total. Do not treat the violation-period endpoint as complete operational restoration.

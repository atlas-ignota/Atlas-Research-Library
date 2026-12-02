---
type: source
kind: legislation
title: "Taking Additional Steps To Address the National Emergency With Respect to Significant Malicious Cyber-Enabled Activities"
author: ["U.S. Bureau of Industry and Security"]
issued: 2024-01-29
publisher: "Federal Register / U.S. Government Publishing Office"
link: "https://www.govinfo.gov/content/pkg/FR-2024-01-29/html/2024-01580.htm"
report-number: "FR Doc. 2024-01580; 89 FR 5698; RIN 0694-AJ35"
tier: 1
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Anonymous compute purchasing and know-your-customer controls","Stolen compute and exposed AI inference servers","Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Taking Additional Steps To Address the National Emergency With Respect to Significant Malicious Cyber-Enabled Activities

**Provenance.** Official NPRM, read by the legal reading agent and checked here at the header/summary. Its status is proposed and subsequently withdrawn: [[Commerce IaaS customer-identification proposal withdrawal - 2026 Unified Agenda]]. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the Federal Register PDF (printed pp. 5698, 5701, 5728 and §§ 7.302–7.308); all quotes and pages match (the f2 wording also recurs in the proposed § 7.301 definition, p. 5726). The pass added section/page locations to v1 and added f4–f5 and their Key numbers from the regulatory text. Full text: Taking Additional Steps To Address Malicious Cyber-Enabled Activities - 2024 IaaS proposed rule - Full text (excerpt: pp. 5698–5703 and the whole proposed regulatory text, pp. 5725–5735).

**Who is behind it.** Commerce/BIS proposed rules under executive authorities; the document is original government text, not evidence of operative customer checks.

## Facts

- Legal status is "Proposed rule; request for comments." (header, p.5698). Issued 2024-01-29; original proposal. ^f1
- Proposed IaaS permits customers to "deploy and run software that is not predefined" (p.5701). Same date; original definition, not a fixed-inference-API exemption. ^f2
- Proposed payment-source records explicitly include "Virtual currency wallet or wallet address identifier" (§7.302(d)(1)(iii)(C)(5), p.5728). Same date; original proposed field. ^f3
- Proposed CIP records would have been kept "for at least two years after the date the Account is closed or the date the Account was last accessed" (§7.302(e)(2), p.5728); a beneficial owner is an individual who "Owns or controls at least 25 percent of the ownership interests of a customer" or exercises substantial control (§7.301, p.5726). Same date; original proposal. ^f4
- Proposed large-model training reports were due "within 15 calendar days of a covered transaction occurring" or of acquiring knowledge of it; foreign-reseller reports were to reach the Department "within 30 calendar days of the covered transaction" (§7.308(c)(1)–(2), p.5733). Same date; original proposal. ^f5

## Views

- BIS sought foreign-customer and beneficial-owner verification, reseller controls, access/payment records and separate reporting of foreign large-model training transactions to deter malicious cyber use (SUMMARY, p.5698; §§7.302–7.304 and 7.308, pp.5727–5734). No measured containment effectiveness is supplied. ^v1

## Summary

This proposal attempted to create a customer-identification program for US IaaS providers and relevant resellers, together with foreign large-model training reporting. The contemplated verification and records would have made foreign compute access more attributable, including when payment was cryptocurrency. These duties never become operative merely because the proposal was published; the later official agenda records withdrawal.

The proposal's product definition and its reporting trigger answer different questions. A GPU rental that allows arbitrary software to run could fit the proposed IaaS concept even when the workload is inference. A fixed inference API is not clearly covered by that definition. That is an interpretation of the wording, not an explicit regulatory carveout. The separate large-model transaction reporting concerns training.

The source is useful as a design comparator with [[Oversight for Frontier AI through a Know-Your-Customer Scheme for Compute Providers]], particularly its payment-source and reseller provisions. Neither document supplies a tested operator-free-agent detector. Recording a wallet or verified customer could improve investigations without certifying current human direction of every workload.

An evaluation would need to test identity verification, effective ownership, customer aggregation, false exclusions and continuing control separately. It would also need a precise accountable principal and an enforcement endpoint. Current duties instead require checking operative financial, sanctions, jurisdictional and export-license rules.

## Key numbers

- NPRM 2024-01-29; comments due 2024-04-29 (header, DATES, p.5698; ^f1). Withdrawal status is in the linked agenda note.
- Beneficial-owner threshold 25 percent (§7.301, p.5726); CIP records kept at least two years after closure or last access (§7.302(e)(2), p.5728) (^f4).
- Training-run report within 15 calendar days; foreign-reseller report to the Department within 30 calendar days (§7.308(c), p.5733) (^f5).

## Methods and limits

Proposal analysis, not current law or compliance advice. Reading focused on scope and CIP/reporting fields. The full text checked here is an excerpt: the front matter and definitions discussion (pp. 5698–5703) plus the complete proposed regulatory text (pp. 5725–5735). The omitted preamble pages (cost analysis, section-by-section discussion) were not re-read.

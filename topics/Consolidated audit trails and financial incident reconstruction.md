---
type: topic
title: "Consolidated audit trails and financial incident reconstruction"
areas: ["AI security and control"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Consolidated audit trails and financial incident reconstruction

**Scope.** The US Consolidated Audit Trail’s reconstruction use, compulsory records, implementation milestones, costs, access/privacy safeguards and funding litigation. Neighbours: [[Compulsory evidence for incident investigations]], [[Incident evidence integrity and independent verification]] and [[Financial trading controls, override and independent verification]].

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **The SEC's 2012 CAT adopting release says existing trails could not accurately or comprehensively reconstruct exchange and ATS equity limit-order books for 6 May; it also records identity, format and coverage gaps.** [Consolidated Audit Trail f2](../sources/AI%20security%20and%20control/2026-10-17/Consolidated%20Audit%20Trail%20-%20SEC%20Rule%20613%20adoption%202012.md)

- **FINRA’s June 2026 comment says linked records sometimes avoid multiple firm requests or substantial investigative effort; it identifies no cases, counts or measured investigation durations.** [Re: Concept Release on the National Market System Plan Governing the Consolidated Audit Trail and Other Audit Trails and Data Sources (File No. S7-2026-12) f1](../sources/AI%20security%20and%20control/2026-10-17/FINRA%20Comments%20on%20CAT%20Governance%20Funding%20and%20Regulatory%20Use%20-%20June%202026.md)

- **CAT LLC's audited statements record operating expenses of $195,364,465 in 2023 and $186,376,256 in 2022; these include amortization and are neither cash outlays nor total industry compliance costs.** [Consolidated Audit Trail, LLC Financial Statements: December 31, 2023 and 2022 f1](../sources/AI%20security%20and%20control/2026-10-17/Consolidated%20Audit%20Trail%20LLC%20-%20Audited%20Financial%20Statements%202023%20and%202022.md)

- **On July 25, 2025, the Eleventh Circuit vacated the CAT's 2023 funding order for arbitrary and capricious allocation and economic analysis, remanding that order while leaving the underlying 2012 rule outside this remedy.** [American Securities Association and Citadel Securities LLC v. U.S. Securities and Exchange Commission f1](../sources/AI%20security%20and%20control/2026-10-17/American%20Securities%20Association%20and%20Citadel%20Securities%20v%20SEC%20-%202025.md)

## Facts

### Access, security and oversight of compulsory data

- SEC OIG's 2023–August 2024 CAT audit found missing proactive measures against external data release and irregular monitoring of policy safeguards; compulsory data access therefore did not establish secure subsequent custody. [Additional Oversight and Monitoring of the SEC’s CAT Usage Is Needed f3](../sources/AI%20security%20and%20control/2026-10-17/Additional%20Oversight%20and%20Monitoring%20of%20the%20SECs%20CAT%20Usage%20Is%20Needed.md)

### Funding authority, economic justification and judicial review

- On July 25, 2025, the Eleventh Circuit vacated the CAT's 2023 funding order for arbitrary and capricious allocation and economic analysis, remanding that order while leaving the underlying 2012 rule outside this remedy. [American Securities Association and Citadel Securities LLC v. U.S. Securities and Exchange Commission f1](../sources/AI%20security%20and%20control/2026-10-17/American%20Securities%20Association%20and%20Citadel%20Securities%20v%20SEC%20-%202025.md)

- The vacated 2023 CAT funding order repeats CAT LLC's $233 million 2023 budget and $518 million historical-cost figure through 2022; both exclude specified firms' and participants' internal reporting-compliance costs and are not independently audited totals. [Joint Industry Plan; Order Approving an Amendment to the National Market System Plan Governing the Consolidated Audit Trail f3](../sources/AI%20security%20and%20control/2026-10-17/CAT%20Funding%20Model%20Approval%20Order%20-%20SEC%202023.md)

### Privacy, identity linkage and investigation access

- The SEC's February 10, 2025 CAT exemption expressly acknowledges reduced regulatory efficiency when investigators must contact broker-dealers for underlying identities; it does not measure the extra time taken. [Order Granting Exemptive Relief, Pursuant to Section 36(a)(1) and Rule 608(e) of the Securities Exchange Act of 1934, from Certain Provisions of Section 6.4(d)(ii)(C) and Appendix D, Sections 9.1, 9.2 and 9.4 of the National Market System Plan Governing the Consolidated Audit Trail f3](../sources/AI%20security%20and%20control/2026-10-17/CAT%20Customer%20Identity%20Exemptive%20Relief%20-%20February%202025.md)

### System cost estimates and reporting-compliance costs

- The SEC's November 15, 2016 plan approval estimates $37.5–65 million to build the central repository and $36.5–55 million annually to operate it, based on the last three bidders; these are central-system estimates excluding specified ancillary expenses, not actual industry-wide costs. [Joint Industry Plan; Order Approving the National Market System Plan Governing the Consolidated Audit Trail f2](../sources/AI%20security%20and%20control/2026-10-17/CAT%20NMS%20Plan%20Approval%20and%20Cost%20Estimates%20-%20SEC%202016.md)

### Operational milestones and usable evidence

- CAT participants' July 2024 progress report dates final customer/account milestone completion to July 15, 2024 against a December 30, 2022 implementation-plan date; earlier transaction functions were already available, so this is not CAT's first usable date. [CAT Q2 & Q3 2024 Quarterly Progress Report f3](../sources/AI%20security%20and%20control/2026-10-17/CAT%20Quarterly%20Progress%20Report%20-%20Q2%20and%20Q3%202024.md)

- The SEC's August 2025 litigation release explicitly credits Consolidated Audit Trail data with analyzing Chen and Zhen's suspicious trades. This documents investigative use of compulsory records, but gives neither an investigation start date nor a comparison estimating time saved. [SEC 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/Justin%20Chen%20and%20Jun%20Zhen%20-%20SEC%20CAT%20investigation%202025.md).
- The SEC explicitly attributes discovery of Stevenson's fraudulent trading scheme to analysis of Consolidated Audit Trail records in its December 2024 summary. This documents actual investigative use; the associated consent order does not itself name CAT or quantify an improvement in investigation speed. [SEC 2024 f1](../sources/AI%20security%20and%20control/2026-10-17/SEC%20Charges%20Florida%20Man%20for%20Manipulative%20Trading%20Scheme%20-%20CAT%20use%202024.md).

### Mandatory common records and usable reconstruction have separate milestones

- The SEC's 2012 CAT adopting release says existing trails could not accurately or comprehensively reconstruct exchange and ATS equity limit-order books for 6 May; it also records identity, format and coverage gaps. [Consolidated Audit Trail f2](../sources/AI%20security%20and%20control/2026-10-17/Consolidated%20Audit%20Trail%20-%20SEC%20Rule%20613%20adoption%202012.md)

- CAT LLC's audited statements record operating expenses of $195,364,465 in 2023 and $186,376,256 in 2022; these include amortization and are neither cash outlays nor total industry compliance costs. [Consolidated Audit Trail, LLC Financial Statements: December 31, 2023 and 2022 f1](../sources/AI%20security%20and%20control/2026-10-17/Consolidated%20Audit%20Trail%20LLC%20-%20Audited%20Financial%20Statements%202023%20and%202022.md)

- The Davidson court denied preliminary relief against CAT at an October 2024 hearing and in its 24 October written order; this procedural outcome did not finally decide the constitutional or privacy claims. [Davidson et al. v. Gensler et al.: Order Denying Preliminary Injunction f1](../sources/AI%20security%20and%20control/2026-10-17/Davidson%20v%20Gensler%20-%20CAT%20Preliminary%20Injunction%20Order%202024.md)

- SEC's 2021 meme-stock report uses CAT alongside other data for short-position analysis, but its CAT sample begins on 24 December 2020 and cannot capture earlier accumulated FDID inventory; a common trail still has historical-coverage limits. [Staff Report on Equity and Options Market Structure Conditions in Early 2021 f2](../sources/AI%20security%20and%20control/2026-10-17/Equity%20and%20Options%20Market%20Structure%20Conditions%20in%20Early%202021.md)

- Brett Redfearn's August 27, 2018 SEC update states that SROs had not yet begun required CAT reporting. This contemporary implementation status distinguishes adoption and approval of the compulsory reporting plan from delivery of the record infrastructure; replacement dates elsewhere were forecasts [Redfearn 2018 f3](../sources/AI%20security%20and%20control/2026-10-17/Statement%20on%20Status%20of%20the%20Consolidated%20Audit%20Trail%20-%202018.md).

### Incident reconstruction and timing

- CFTC/SEC staff reconstructed a 75,000-contract E-mini sale algorithm that targeted 9% of preceding-minute volume without regard to price or time; the report documents the May 6, 2010 event. [Findings Regarding the Market Events of May 6, 2010: Report of the Staffs of the CFTC and SEC to the Joint Advisory Committee on Emerging Regulatory Issues f2](../sources/AI%20security%20and%20control/2026-10-17/Findings%20Regarding%20the%20Market%20Events%20of%20May%206%202010.md)

- SEC investigator Gregg Berman says a dedicated team worked on equity-data aggregation for three months after the May 2010 Flash Crash, with June collection reaching one database in mid-August. This is a participant's reconstruction account, not four months of pure collection or a CAT-effect estimate. [Berman 2010 f2](../sources/AI%20security%20and%20control/2026-10-17/Market%20Participants%20and%20the%20May%206%20Flash%20Crash.md).
- SEC chair Mary Schapiro said reconstructing a few hours of Flash Crash trading required dozens of specialists four months to aggregate and process information. Her July 2012 retrospective concerns that preparation work, rather than the later report's publication lag or measured post-CAT performance. [Schapiro 2012 f1](../sources/AI%20security%20and%20control/2026-10-17/Opening%20Statement%20on%20the%20Consolidated%20Audit%20Trail%20-%20Schapiro%202012.md).
- Kirilenko and colleagues' Flash Crash transaction records include counterparties, price, size, second-level timing, sequence, order identifiers and aggressor status. The authors do not observe unexecuted orders; this E-mini reconstruction therefore illustrates both detailed executed-trade evidence and a remaining message-level observation boundary [Kirilenko et al. 2017 f2](../sources/AI%20security%20and%20control/2026-10-17/The%20Flash%20Crash%20-%20High-Frequency%20Trading%20in%20an%20Electronic%20Market.md).

### Operational utility, financing and access

- FINRA’s June 2026 comment says linked records sometimes avoid multiple firm requests or substantial investigative effort; it identifies no cases, counts or measured investigation durations. [Re: Concept Release on the National Market System Plan Governing the Consolidated Audit Trail and Other Audit Trails and Data Sources (File No. S7-2026-12) f1](../sources/AI%20security%20and%20control/2026-10-17/FINRA%20Comments%20on%20CAT%20Governance%20Funding%20and%20Regulatory%20Use%20-%20June%202026.md)

## Views

## Contradictions

## Key numbers

## Open questions

## Gaps

User testimony about easier investigation lacks measured case-level speed comparisons. Central repository expense, financing stocks and firms’ compliance costs cannot be substituted for each other.

## Sources

- [Additional Oversight and Monitoring of the SEC’s CAT Usage Is Needed](../sources/AI%20security%20and%20control/2026-10-17/Additional%20Oversight%20and%20Monitoring%20of%20the%20SECs%20CAT%20Usage%20Is%20Needed.md) · tier 1 · report · 2025
- [American Securities Association and Citadel Securities LLC v. U.S. Securities and Exchange Commission](../sources/AI%20security%20and%20control/2026-10-17/American%20Securities%20Association%20and%20Citadel%20Securities%20v%20SEC%20-%202025.md) · tier 1 · report · 2025
- [Consolidated Audit Trail](../sources/AI%20security%20and%20control/2026-10-17/Consolidated%20Audit%20Trail%20-%20SEC%20Rule%20613%20adoption%202012.md) · tier 1 · legislation · 2012
- [Davidson et al. v. Gensler et al.: Order Denying Preliminary Injunction](../sources/AI%20security%20and%20control/2026-10-17/Davidson%20v%20Gensler%20-%20CAT%20Preliminary%20Injunction%20Order%202024.md) · tier 1 · report · 2024
- [Findings Regarding the Market Events of May 6, 2010: Report of the Staffs of the CFTC and SEC to the Joint Advisory Committee on Emerging Regulatory Issues](../sources/AI%20security%20and%20control/2026-10-17/Findings%20Regarding%20the%20Market%20Events%20of%20May%206%202010.md) · tier 1 · report · 2010
- [Joint Industry Plan; Order Approving an Amendment to the National Market System Plan Governing the Consolidated Audit Trail](../sources/AI%20security%20and%20control/2026-10-17/CAT%20Funding%20Model%20Approval%20Order%20-%20SEC%202023.md) · tier 1 · legislation · 2023
- [Market Participants and the May 6 Flash Crash](../sources/AI%20security%20and%20control/2026-10-17/Market%20Participants%20and%20the%20May%206%20Flash%20Crash.md) · tier 1 · post · 2010
- [Order Granting Exemptive Relief, Pursuant to Section 36(a)(1) and Rule 608(e) of the Securities Exchange Act of 1934, from Certain Provisions of Section 6.4(d)(ii)(C) and Appendix D, Sections 9.1, 9.2 and 9.4 of the National Market System Plan Governing the Consolidated Audit Trail](../sources/AI%20security%20and%20control/2026-10-17/CAT%20Customer%20Identity%20Exemptive%20Relief%20-%20February%202025.md) · tier 1 · legislation · 2025
- [CAT Q2 & Q3 2024 Quarterly Progress Report](../sources/AI%20security%20and%20control/2026-10-17/CAT%20Quarterly%20Progress%20Report%20-%20Q2%20and%20Q3%202024.md) · tier 2 · report · 2024
- [Consolidated Audit Trail, LLC Financial Statements: December 31, 2023 and 2022](../sources/AI%20security%20and%20control/2026-10-17/Consolidated%20Audit%20Trail%20LLC%20-%20Audited%20Financial%20Statements%202023%20and%202022.md) · tier 2 · report · 2025
- [Joint Industry Plan; Order Approving the National Market System Plan Governing the Consolidated Audit Trail](../sources/AI%20security%20and%20control/2026-10-17/CAT%20NMS%20Plan%20Approval%20and%20Cost%20Estimates%20-%20SEC%202016.md) · tier 2 · legislation · 2016
- [Re: Concept Release on the National Market System Plan Governing the Consolidated Audit Trail and Other Audit Trails and Data Sources (File No. S7-2026-12)](../sources/AI%20security%20and%20control/2026-10-17/FINRA%20Comments%20on%20CAT%20Governance%20Funding%20and%20Regulatory%20Use%20-%20June%202026.md) · tier 2 · report · 2026
- [Staff Report on Equity and Options Market Structure Conditions in Early 2021](../sources/AI%20security%20and%20control/2026-10-17/Equity%20and%20Options%20Market%20Structure%20Conditions%20in%20Early%202021.md) · tier 2 · report · 2021
- [Statement on Status of the Consolidated Audit Trail](../sources/AI%20security%20and%20control/2026-10-17/Statement%20on%20Status%20of%20the%20Consolidated%20Audit%20Trail%20-%202018.md) · tier 2 · post · 2018
- [The Flash Crash: High‐Frequency Trading in an Electronic Market](../sources/AI%20security%20and%20control/2026-10-17/The%20Flash%20Crash%20-%20High-Frequency%20Trading%20in%20an%20Electronic%20Market.md) · tier 2 · paper · 2017
- [Justin Chen; Jun Zhen](../sources/AI%20security%20and%20control/2026-10-17/Justin%20Chen%20and%20Jun%20Zhen%20-%20SEC%20CAT%20investigation%202025.md) · tier 3 · article · 2025
- [Opening Statement at SEC Open Meeting: Consolidated Audit Trail](../sources/AI%20security%20and%20control/2026-10-17/Opening%20Statement%20on%20the%20Consolidated%20Audit%20Trail%20-%20Schapiro%202012.md) · tier 3 · post · 2012
- [SEC Charges Florida Man for Manipulative Trading Scheme](../sources/AI%20security%20and%20control/2026-10-17/SEC%20Charges%20Florida%20Man%20for%20Manipulative%20Trading%20Scheme%20-%20CAT%20use%202024.md) · tier 3 · article · 2024

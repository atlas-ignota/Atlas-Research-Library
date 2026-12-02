---
type: source
kind: report
title: "Interagency Guidance on Third-Party Relationships: Risk Management"
author: ["Board of Governors of the Federal Reserve System","Federal Deposit Insurance Corporation","Office of the Comptroller of the Currency"]
issued: 2023-06-06
publisher: "Federal Reserve"
link: "https://www.federalreserve.gov/frrs/guidance/interagency-guidance-on-third-party-relationships.htm"
report-number: "SR 23-4; OCC Bulletin 2023-17"
accessed: 2026-10-16
tier: 1
areas: ["AI security and control"]
topics: ["Third-party service exits and continuity of customer state"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Interagency Guidance on Third-Party Relationships: Risk Management

**Provenance.** Read the official FRRS text's overview, planning, operational-resilience due diligence, contractual continuity/termination, ongoing monitoring, termination and supervisory-review sections on 2026-10-16. Guidance dates itself 6 June 2023; the transmitting SR letter is 7 June. [OCC bulletin](https://www.occ.gov/news-issuances/bulletins/2023/bulletin-2023-17.html) confirms the issuance and rescissions. [[OCC September 2026 - Proposed third-party guidance remains a proposal]] records a later proposal without treating it as final.

**Who is behind it.** Joint US federal banking supervisors. It describes sound risk management while underlying safety/soundness and legal-compliance duties remain binding. Guidance expressly disclaims creating new legal requirements; vendors' summaries often overstate it as a uniform mandatory exit-test regime.

## Facts

- Guidance "does not have the force and effect of law" and "does not impose any new requirements" (footnote 2). Banks remain responsible for safe/sound, legally compliant activities when performed through third parties (A. Overview). As of text read 2026-10-16; original joint guidance. ^f1
- Planning includes contingency plans for transition to another supplier or insourcing (C.1). Due diligence considers "dependency on a single provider for multiple activities" and interoperability/end-of-life issues (C.2(i)). Same as-of date; original guidance. ^f2
- Contracts may specify joint continuity testing and transfer of accounts/data/activities "without penalty" on provider bankruptcy, failure or interruption (C.3(i)); recovery-time and recovery-point objectives are contemplated. Same as-of date; original guidance. These are risk-based considerations, not one universal live exit-test mandate. ^f3
- Termination planning considers "capabilities, resources, and the time frame" for moving or insourcing, legal/regulatory/customer effects, fees, data destruction/retention, system access and joint IP (C.5). Same as-of date; original guidance. ^f4
- Examiners can "perform transaction testing or review results of testing" (E), consider remediation/risk ratings and examine relevant third-party functions using legal authority. Same as-of date; original supervisory-process description. This is not an assertion that they exercised a particular provider exit. ^f5

## Views

- **Library inference:** the US principles support asking whether a substitute is operationally and legally feasible, but this text alone cannot substantiate a claim that every bank must maintain an annually demonstrated migration to another cloud or AI provider. ^v1

## Summary

The guidance organises risk management across the whole relationship: planning, due diligence, contract negotiation, monitoring and termination. Higher-risk activities, including critical activities, warrant greater rigor, but implementation should match the bank and relationship. Banks cannot avoid their safety/soundness and legal obligations through outsourcing.

For provider failure, relevant considerations appear before termination. Planning should cover a move to another party or back in house. Due diligence should examine provider resilience and single-provider dependencies. Contracts can set recovery objectives, joint testing and transfer rights in failure. Monitoring should examine actual disruptions and test results.

The termination section then identifies the practical ingredients of a transition: alternatives, staff and technical capability, time, cost, law, customer effects, data disposition and intellectual property. Supervisory review can challenge risk management and use transaction testing or existing test results, but the section is not a report on exercised exits.

Legal status matters for the comparison with DORA. The document explicitly says supervisory guidance has no force of law and creates no new requirements, while existing banking law still applies. It should be described as supervisory risk-management guidance, rather than a new directly binding migration rule. A September 2026 OCC proposal would tailor third-party guidance further; that publication calls itself a proposal and is recorded separately. No AI-model-provider-specific exit order or completed substitution test is reported here.

## Key numbers

- No universal exit deadline, testing interval or measured substitution outcome in the cited guidance.

## Methods and limits

- Primary guidance, not examination findings. General descriptions of examiner activities do not establish what happened at a named bank.
- Relationship termination can mean discontinuing an activity; it is not always substitution preserving the same service.

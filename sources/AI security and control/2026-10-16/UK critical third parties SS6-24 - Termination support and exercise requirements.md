---
type: source
kind: report
title: "SS6/24: Operational resilience: Critical third parties to the UK financial sector"
author: ["Bank of England","Prudential Regulation Authority","Financial Conduct Authority"]
issued: 2024-11-12
publisher: "Bank of England"
link: "https://www.bankofengland.co.uk/-/media/boe/files/prudential-regulation/supervisory-statement/2024/ss624-november-2024.pdf"
report-number: "SS6/24"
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

# SS6/24: Operational resilience: Critical third parties to the UK financial sector

**Provenance.** Official SS6/24, read §§3.14, 6.36–6.41, 6.56–6.60 and 7 on 2026-10-16. [Accompanying final policy](https://www.fca.org.uk/publications/policy-statements/ps24-16-operational-resilience-critical-third-parties-uk-financial-sector) is dated 12 November 2024; final rules took effect 1 January 2025, applying to a provider when its Treasury designation takes effect. Extraction has a stray Basel cover string; see full-text converter notes.

**Who is behind it.** Joint UK regulators' explanation of provider rules. The rulebook instruments remain determinative. It is not a report on results from already-designated providers' exercises, nor an accreditation of each customer arrangement.

## Facts

- Requirement 8 requires "effective, orderly and timely termination" support and recovery/return of firm assets, with transfer where applicable (p. 45). Causes can include insolvency, unrecoverable incident and legal/regulatory action (§§6.56–6.58). As of final statement read 2026-10-16; original rule text reproduced by the regulators. ^f1
- CTPs should provide plans and "reasonable support" during transition (§6.59, p. 46). This "does not extend to a requirement or expectation" to transfer ownership/grant use of proprietary IP beyond what is necessary for orderly termination/transition. Same as-of date; original supervisory explanation. It does not promise model weights or a replacement model. ^f2
- A CTP must share its "appropriate maximum tolerable level of disruption" with customer firms (§6.41); §6.37 distinguishes this from the firms' own impact tolerances. Same as-of date; original expectations. ^f3
- General evidence combines self-assessments, scenario testing, incident-playbook exercises and requested information (§7.2). The first playbook exercise is within "the first twelve months of designation" and "at least biennially thereafter" (§7.24), using a representative customer sample. Same as-of date; original requirements, not completed exercises. ^f4
- Firms are not directly required by these rules to participate in the CTP's exercises (§7.27), while regulators can participate "in an observing capacity" (§7.31). Same as-of date; original explanation. A playbook exercise's existence would not itself establish an exercised exit. ^f5
- The document explicitly identifies shared "artificial intelligence/machine learning" models, correlated behaviour and model drift as an example of a potential system-wide vulnerability (§3.14, pp. 12–13). Same as-of date; original policy example, not a designation or finding against a named model provider. ^f6

## Views

- **Library inference:** provider-side cooperation duties can reduce exit friction while leaving the main substitution challenge intact. For proprietary model services, data return and temporary assistance cannot be treated as a right to reproduce model capability. ^v1

## Summary

The UK CTP regime adds a provider-side layer to firms' own resilience obligations. It focuses on systemic third-party services and requires mapping, tolerable-disruption measures, incident management, evidence and exercises. Designation is the entry point for a particular provider's duties. This does not replace the regulated firm's duty to assess and manage its own dependency.

Termination support is particularly relevant to model withdrawal. The supplier must prepare to facilitate orderly cessation and, where applicable, transfer, and make firm assets recoverable. The accompanying explanation anticipates legal prohibition, supervisory action and insolvency as well as commercial causes. It asks providers to share plans with their customers and avoid undue barriers during transition.

These duties have a meaningful boundary: they do not generally force a proprietary technology supplier to hand its intellectual property to a rival or customer. That matters for models whose capability cannot be reconstructed from exported customer data. Contractual rights to data and support therefore should not be used as evidence that users can run or replace the model.

The regime requires scenario testing and collaborative playbook exercises, with first and recurring deadlines linked to designation. Those activities can be observed by authorities. The cited text establishes the mechanism but contains no exercise results and no measured supplier migration. Its explicit shared-AI-model example shows that the framework anticipates AI dependencies, while leaving open when particular model services are designated and what their customers can actually substitute.

## Key numbers

- Interim self-assessment within three months of designation; annual thereafter (§7.3).
- First playbook exercise within twelve months; at least every two years thereafter (§7.24). These are exercise deadlines, not exit times.

## Methods and limits

- Read final joint supervisory statement and commencement statement. No provider designation list or test result was independently audited in this note.
- An incident-communication exercise, a provider recovery test and an actual customer exit are separate evidence classes.

## 2026-10-16 — codex-1 — gpt-6 (Codex): observed withdrawal search

**Provenance.** Public Bank of England/FCA CTP and AI-provider withdrawal searches, 2026-10-16; read the Bank’s [10 July 2026 announcement](https://www.bankofengland.co.uk/news/2026/july/uk-financial-regulators-to-begin-overseeing-critical-third-parties-announced-by-hmt). It places the first four designations’ oversight start on July 13, 2026. The existing [[UK designated critical third parties - FCA July 2026]] records the related FCA page.

- **Search finding, not proof of non-use:** no public named UK CTP prohibition or equivalent supervised withdrawal of an AI model service was located, and no allowed continuity interval or exception was verified. Public commencement and a rule requiring termination support do not establish an executed migration. ^c1-20261016-v1

- **Library inference:** [[Synapse - Trustee sixteenth status report April 2025]] shows why transition support must have an owner, funding and surviving technical expertise: estate reconciliation ended while expected balances remained unpaid and no successor had accepted the remaining data-preservation obligations. ^c1-20261016-v2

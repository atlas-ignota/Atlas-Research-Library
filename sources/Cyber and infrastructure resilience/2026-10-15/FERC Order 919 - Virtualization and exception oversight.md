---
type: source
kind: legislation
title: "Order No. 919; Virtualization Reliability Standards"
author: ["Federal Energy Regulatory Commission"]
issued: 2026-03-19
publisher: "Federal Energy Regulatory Commission; Federal Register"
link: "https://www.govinfo.gov/content/pkg/FR-2026-03-24/html/2026-05716.htm"
report-number: "Order 919; RM24-8-000; 194 FERC ¶ 61,209"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power cloud services and shared responsibility","Grid reliability mandates and implementation timing"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FERC Order 919 — Virtualization and exception oversight

**Provenance.** Read official issued PDF's approval, implementation and exception-program discussion (pp.1–2,10–15,23–27), with Federal Register publication March 24 and effective-date field checked. Issued PDF: https://www.ferc.gov/sites/default/files/2026-03/RM24-8-000.pdf (helper 0c95408739dc1abd.txt). Same work as the published rule, not a separate order.

**Who is behind it.** FERC's binding approval under FPA §215. Comments include NERC, utilities, EEI, MRO forum and GE Vernova; the order reports those comments, which were not independently reread. Supports modernization while requiring oversight of self-invoked exceptions.

## Facts

- FERC approves 11 revised CIP standards plus four new and 18 revised definitions (¶1). Original legal action March 19, 2026; final rule effective May 26, 2026 (Federal Register Dates). ^f1
- Default standards implementation is 24 months after the approving order's effective date, advanced to the first calendar-quarter start; early adoption is allowed at six, 12 or 18 months (¶14). Original approved schedule. The currently retrieved NERC catalogue lists July 1, 2028 for CIP-009-7.1; final-rule effectiveness is not that date. ^f2
- NERC must establish criteria, documentation and alternative mitigation, mandatory reporting to the ERO and an annual aggregate report for "per system capability" exceptions (¶¶32–38). The program must be "available in time for the early adoption" (¶35). Original directive, with no fixed new-standards filing deadline. ^f3
- The first annual report is due 12 months after mandatory compliance with the virtualization suite (¶38). Original deadline rule; July 2029 follows from a July 2028 mandatory date, rather than the rule's May 2026 effectiveness. ^f4

## Views

- FERC accepts virtualization's flexibility and security benefits but rejects an unobservable exception system: entities must record why a control cannot be performed and what alternative mitigation applies (¶¶31–35). Regulatory judgment, not a measured improvement estimate. ^v1

## Summary

Order 919 is both a completed modernization approval and a new oversight workstream. It accommodates virtual assets and Shared Cyber Infrastructure across the CIP suite, while replacing the old technical-feasibility approach with system-capability language subject to documentation and reporting.

The next step is not necessarily another standards project. FERC expressly permits NERC to use Rules of Procedure, guidance or standards modifications for exception criteria. The obligation is that the program be ready when early adopters can use it. Counting it as a directive to file a new CIP standard by a specific date would misstate the order.

For a survivability proposal, this creates an important design precedent: legacy limitations can be paired with explicit compensating measures and aggregate reporting rather than silently excusing performance. It does not itself impose an independent recovery-time or grid-service survival target. The revised recovery standard retains a separate scope and testing regime; see [[CIP-009 - Recovery testing scope and restoration targets]].

## Key numbers

- 11 standards; 4 new/18 changed definitions: ¶1.
- Early adoption: 6/12/18 months; default: 24 months plus quarter start, ¶14.
- Annual report: 12 months after mandatory compliance, ¶38.

## Methods and limits

Rulemaking and administrative oversight. No observed deployment costs or performance outcomes established by this reading. The issued PDF contains a publication-date placeholder; the published Federal Register supplies May 26, 2026. The July 2028 catalogue date was separately read in raw NERC HTML.

## Addition — 2026-10-15, codex-2, gpt-6 (Codex): cloud scope

**Provenance.** Read footnote83 in the existing official-order full text (physical PDF30/printed28), then retrieved and read GE Vernova's four-page November21,2025 filing. No change to existing topic assignments.

- FERC expressly excludes GE Vernova's recommendations about cloud deployment models: "outside of the scope of this proceeding and thus not considered." (footnote83). As of Order919,2026; original Commission disposition. Virtualization approval therefore must not be cited as approval of those third-party cloud deployment models. ^c2cloud20261015-f1
- GE's requested architectures, assurance artifacts and hosted recovery are vendor views, not adopted provisions; see [[GE Vernova virtualization comments - Cloud recovery and assurance]]. ^c2cloud20261015-v1

## 2026-10-16 — codex-1 — gpt-6 (Codex): public-record positions

**Provenance.** Read [FERC's March 19, 2026 release](https://www.ferc.gov/news-events/news/ferc-action-new-reliability-safeguards-american-power-grid) alongside the existing order note. This adds political attribution, not a new interpretation of operative clauses.

- **Fact — vote record.** The official release says the package including this final virtualization rule was "unanimously approved" (opening). Original official account, March 19, 2026; no named dissent or roll call supplied. ^c1politics20261016-f1
- **View — Laura Swett.** Her accompanying statement favors modernized grid security and dependable supply. The release describes efficiency and flexibility from virtualization together with continued oversight of alternatives (rule summary). ^c1politics20261016-v1

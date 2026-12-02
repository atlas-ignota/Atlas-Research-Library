---
type: source
kind: report
title: "US DOT AI Strategy FY26-27 Part III: DOT Compliance Plan for OMB Memorandum M-25-21 (September 2025)"
author: ["Department of Transportation"]
issued: 2025
publisher: "Department of Transportation"
link: "https://www.transportation.gov/media/991"
accessed: 2026-10-19
tier: 1
areas: ["AI security and control"]
topics: ["Government AI procurement and audit"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# US DOT AI Strategy FY26-27 Part III: DOT Compliance Plan for OMB Memorandum M-25-21 (September 2025)

## Provenance
Official 11-page Part III of DOT's FY2026–2027 AI Strategy, expressly dated September 2025. Read the fetched PDF. Landing page: https://www.transportation.gov/policy-initiatives/artificial-intelligence/part-iii-dot-compliance-plan-omb-memorandum-m-25-21 . This part is the compliance plan, not the entire multipart strategy.

## Who is behind it
DOT's own management plan frames governance as enabling faster adoption. It reports architecture and intended processes; there is no independent demonstration of deployment gates, fallback execution or production monitoring.

## Facts
- The plan admits "a gap exists in the core technical and enabling capabilities required for execution at scale" (introduction, p. 1). Original DOT maturity-assessment account as of September 2025; underlying assessment not read. ^f1
- For high-impact deployment, owners upload an impact assessment and risk-mitigation plan; "The CDAIO and the SR2 Committee must then formally review and approve these documents" (implementation section, p. 10). Original plan, September 2025. ^f2
- The plan describes a deployment gate: "An AI system is technically and procedurally blocked from deployment into the TrAIN production environment" without documented CDAIO clearance in TrUCKR (p. 11). Original agency claim, September 2025; not an observed bypass test. ^f3
- Its intended stop process requires "an alternative, non-AI-dependent process" and says the operating administration will revert to the alternative on suspension (p. 11). Restart needs restored compliance and new CDAIO clearance; irreparable failures trigger permanent ATO revocation. Original planned procedure, September 2025; no actual suspension identified. ^f4
- Monitoring is partly prospective: "automated tools will eventually report on model performance, data drift, and compliance with documented usage parameters" (p. 11). Original statement as of September 2025. ^f5
- Waivers, denials and revocations are tracked in TrUCKR and the CDAIO certifies ongoing validity "on an annual basis" (determinations section, p. 10). Original process; no grant, reason or term is supplied for a particular case. ^f6

## Views
- DOT argues documented, proportionate governance permits faster innovation, with central scrutiny for high-impact uses and distributed accountability for other uses (pp. 6–10). This is the department's design rationale, without measured deployment-speed or safety results. ^v1

## Summary
DOT offers an unusually concrete description of how its M-25-21 controls are intended to fit operational authorization. A sponsoring operating administration makes an initial classification in the Transportation Use Case Knowledge Repository, TrUCKR. The Chief Data and AI Officer reviews it before access to development environments, consults the Safety, Rights, and Security Review Committee when a use may be high impact, and records a final decision. Appeals go to the NETT Council, the department's AI Governance Board.

The same repository records impact assessments, mitigation plans, authorizations and waiver decisions. A high-impact system must receive formal review and clearance before entering the Transportation AI-enabled Network, TrAIN, production environment. The plan separates implementation by the sponsoring administration from central oversight and authorization.

The stop pathway assigns distinct actors. If monitoring reveals noncompliance, the CDAIO consults the review committee and directs the Chief Product and Technology Officer to suspend AI functionality. An alternative process is a prerequisite for deployment, so the operating administration is supposed to continue its mission without the AI. Restored compliance and a fresh clearance precede restart; permanent ATO revocation follows when minimum standards cannot be met.

These details should not be read as evidence that every component existed at publication. DOT explicitly acknowledges technical execution gaps, says TrUCKR will continue to be developed, and describes automated monitoring as eventual. The plan names no executed suspension, test of fallback, waiver grant or waiver expiry. Its value is the specified control design against which later implementation can be checked.

## Key numbers
- Annual waiver certification (p. 10); FY2026–2027 strategy period does not change the plan's September 2025 date.

## Methods and limits
- Read relevant architecture and risk sections in their surrounding text; future-tense capabilities remain prospective.
- No claim here that DOT actually stopped a use or that the specified gate is technically unbypassable.

---
type: source
kind: report
title: "Project 2023-09: Consideration of Issues and Directives"
author: ["North American Electric Reliability Corporation"]
issued: 2026-07-08
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/projects/2023-09/informal-posting-2/project-2023-09_consideration_of_issues_and_directives_070726.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power cloud services and shared responsibility"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Project 2023-09: Consideration of Issues and Directives

**Provenance.** July 2026 drafting-team rationale accompanying the drafts. Read the scope/risk material and pp. 6–12 justification of 100-series versus CIP-016. It predates the August 21 close and cannot be the disposition of those comments.

**Who is behind it.** Drafting team explaining its own architecture choice; persuasive rationale, not field performance or a commenter-by-commenter response.

## Facts

- The team considered a narrow CIP-016 bridge for selected EACMS-related SaaS, including SIEM/EDR/XDR and limited MFA, while excluding low-impact systems (p. 7). Exact label: "Initial Consideration of a CIP-016 Approach". As of July 2026; original account of drafting deliberation. ^f1

## Views

- The team rejects the narrow bridge as primary solution because it could create gaps/duplication across governance, access, monitoring, incident response, recovery and supply chain in hybrid systems (pp. 8–11). ^v1
- It argues certificates/contracts do not uniformly cover provider regions, service layers or subcontractors, and that nested SaaS, APIs, configurations and identity links may present the principal risk (p. 9). It keeps utilities accountable despite outsourced implementation (p. 11). ^v2

## Summary

The rationale is stronger than a generic cloud-benefits statement: it recognizes layered suppliers, indirect dependencies and the insufficiency of generalized assurance. It explains why the DT chose a coherent service/function framework over a standalone exception. That intellectual choice does not establish the maturity or completeness of the July requirements. Its discussion of incident response and recovery describes domains the intended suite must address; the implementation plan still lists corresponding future drafts.

## Key numbers

- CIP-016 versus 100-series denotes alternative standards architectures, not competing tested systems.

## Methods and limits

Team reasoning and project-scope traceability. Do not describe it as the formal consideration of February or August comments, or infer specific acceptance of Black Hills, MACD or HQ proposals from thematic overlap.

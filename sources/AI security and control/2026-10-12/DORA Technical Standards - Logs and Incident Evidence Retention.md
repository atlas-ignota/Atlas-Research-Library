---
type: source
kind: legislation
title: "Commission Delegated Regulation (EU) 2024/1774 of 13 March 2024 supplementing Regulation (EU) 2022/2554 of the European Parliament and of the Council with regard to regulatory technical standards specifying ICT risk management tools, methods, processes, and policies and the simplified ICT risk management framework"
author: ["European Commission"]
issued: 2024-03-13
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX%3A02024R1774-20240625"
report-number: "Commission Delegated Regulation (EU) 2024/1774"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Evidence preservation agreements for AI incident review","Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Commission Delegated Regulation (EU) 2024/1774 of 13 March 2024 supplementing Regulation (EU) 2022/2554 of the European Parliament and of the Council with regard to regulatory technical standards specifying ICT risk management tools, methods, processes, and policies and the simplified ICT risk management framework

**Provenance.** Delegated reader read Article 12 in official indexed English text; root rechecked clauses and Article 22(d) on 2026-10-12. Full EUR-Lex opens were robot-blocked. Related [May 15, 2025 corrigendum](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ%3AL_202590420) corrects Article 22(d)'s cross-reference; this note does not rely on that reference.

**Who is behind it.** European Commission's financial-sector ICT technical standards. Financial-entity scope, not a universal model-developer duty.

## Facts

- Article 12 requires "logging procedures" covering specified ICT event categories, retention and handling/security measures. As of indexed original/consolidated text accessed 2026-10-12; original law. ^f1
- Article 12 sets duration using "business and information security objectives", event purpose and ICT risk assessment. Same text; original; no common numerical period in this clause. ^f2
- Article 12 protects logs against "tampering, deletion, and unauthorised access", detects logging failures and synchronizes system clocks. Same text; original. ^f3
- Article 22(d) requires "retain all evidence" relating to ICT incidents, for no longer than necessary, proportionate to criticality and applicable law. Same text; original, retention duty subject to stated conditions. ^f4

## Views

- No empirical assessment; regulatory obligations.

## Summary

These standards connect incident investigation with the reliability of the logging process. The Facts address both event records and the infrastructure used to produce them. They also distinguish purpose/risk-based ordinary log retention from incident-specific evidence retention. Financial entities have a regulated setting; these provisions cannot be applied to every agent platform merely because it supplies AI.

**Library inference.** A retention duration cannot compensate for a record that is incomplete, altered or impossible to place in time. Reviewing an agent incident should therefore examine evidence integrity and logging failure alongside storage lifetime. A disabled recorder can create uncertainty even when the nominal policy promises long preservation.

The incident-specific duty also suggests an operational distinction between ordinary expiration and a documented preservation decision. This note does not establish a platform's actual hold process.

Purpose and criticality remain constraints on the retention choice. Keeping everything indefinitely is not the conclusion of this reading. A useful compact would identify the questions investigators must answer, the artifacts supporting those questions and the justified review period.

Validation should include compromised or failed logging and clock disagreement, comparing recovered records with independently recorded actions. This is a proposed readiness exercise; a statutory requirement is not evidence that such a system has been deployed or tested successfully.

## Key numbers

- No shared numerical duration in the Article 12 rule read (^f2).

## Methods and limits

Indexed statutory excerpts; complete corrected text and concrete entity applicability need later verification.

## Access capture and recorder failure — 2026-10-15, codex-2, gpt-6 (Codex)

**Provenance of addition.** Read Article12 in the archived official source text held with this note; no fresh EUR-Lex consolidation check. Existing topics retained.

- Article12(2)(c)(i) requires logging of "logical and physical access control" and identity-management events; (e) requires "measures to detect a failure of logging systems" (Article12). As of the archived edition read2026-10-15; original legal text. The regulated actor is a financial entity; this is not a blanket direct duty on every AI provider. ^c2-access-f1

**Library inference.** This supplies a regulatory basis for checking recorder health and access-event coverage, alongside the integrity/retention requirements already recorded here. It does not mandate a particular commercial transparency product or establish that a provider passed a completeness test.

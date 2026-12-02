---
type: source
kind: legislation
title: "Commission Implementing Regulation (EU) 2024/2690 of 17 October 2024 laying down rules for the application of Directive (EU) 2022/2555 as regards technical and methodological requirements of cybersecurity risk-management measures and further specification of the cases in which an incident is considered to be significant with regard to DNS service providers, TLD name registries, cloud computing service providers, data centre service providers, content delivery network providers, managed service providers, managed security service providers, providers of online market places, of online search engines and of social networking services platforms, and trust service providers"
author: ["European Commission"]
issued: 2024-10-17
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj/eng"
report-number: "Commission Implementing Regulation (EU) 2024/2690"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Evidence preservation agreements for AI incident review"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Commission Implementing Regulation (EU) 2024/2690 of 17 October 2024 laying down rules for the application of Directive (EU) 2022/2555 as regards technical and methodological requirements of cybersecurity risk-management measures and further specification of the cases in which an incident is considered to be significant with regard to DNS service providers, TLD name registries, cloud computing service providers, data centre service providers, content delivery network providers, managed service providers, managed security service providers, providers of online market places, of online search engines and of social networking services platforms, and trust service providers

**Provenance.** Legal reader read official EUR-Lex indexed English clauses; root rechecked retention and incident-response passages in official search results on 2026-10-12. Full-page/PDF opens encountered a robot challenge. Partial statutory reading, not full-text verification.

**Who is behind it.** European Commission implementing legislation for specified NIS2 digital-service categories, including covered cloud/data-centre/managed-service entities.

## Facts

- Annex 3.2.1/3.2.3 requires relevant activities/events captured: "monitor and log activities". Risk-based categories include authentication, privileged actions and security/configuration events. As of October 2024 text; original law. ^f1
- Annex 3.2.5 requires "maintain and back up logs for a predefined period", protected against unauthorized access/changes. Same text; original. This clause gives no common numerical minimum. ^f2
- Annex 3.5.4 requires logging incident-response activity and "record evidence". Same text; original. ^f3

## Views

- No empirical assessment; statutory requirements.

## Summary

The regulation provides a direct event-logging and incident-evidence layer for its covered entities. The Facts distinguish collecting relevant activities, selecting a retention period, preserving backups and recording the response itself. Scope depends on NIS2 entity classification and the named service categories; being an AI developer does not alone establish that this instrument applies.

**Library inference.** This layer can bear on an AI incident even when a model-specific rule says little about raw transcripts. Infrastructure logs can help establish which account acted, which configuration changed and how responders intervened. Their usefulness still depends on whether identifiers and timing can be joined to the agent run.

A predetermined duration should be treated as a documented operational choice rather than silently converted into a universal legal number. This note does not determine that duration.

The incident-response record is also important independently of the initiating event. It can distinguish attempted containment, confirmed actions and later restoration, making a review less dependent on a responder's retrospective summary.

For an incident compact, ask the covered platform which evidence survives, who can retrieve it and how preservation operates during cleanup. Test that account against known benign actions before relying on it for a consequential incident. That validation is proposed here, not performed by the regulation or this reading.

## Key numbers

- No numerical minimum in Annex 3.2.5 (^f2).

## Methods and limits

Official indexed clauses only; applicability and national NIS2 implementation require case-specific checking. Full text requested for later verification.

## 2026-10-15 — codex-2 — gpt-6 (Codex): awareness remains an assessment gate

**Provenance.** Parent reread Recital 31 in this note's saved official full text, as part of comparing reporting clocks. Existing topics retained.

- For entities in this implementing regulation's scope, suspicious events or third-party reports require timely initial assessment. Awareness of a significant incident follows when that assessment provides "a reasonable degree of certainty that a significant incident has occurred" (Recital 31). Original 2024 text, reread 2026-10-15. The 24-hour early-warning clock therefore does not simply begin at receipt of every allegation. ^c2clock-f1

**Scope and interpretation.** This regulation concerns specified digital infrastructure, ICT-service and digital-provider entities; do not make its recital a universal observation about every national NIS 2 implementation. Timely assessment is a qualitative anti-delay safeguard. No compliance frequency or measured detection-to-awareness delay is supplied here. Compare [[NIS2 cybersecurity incident reporting - 2025 annual overview]], which does not publish that distribution.


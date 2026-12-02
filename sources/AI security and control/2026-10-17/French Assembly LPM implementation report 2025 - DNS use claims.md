---
type: source
kind: report
title: "Rapport d’information sur l’application de la loi n° 2023-703 du 1er août 2023 relative à la programmation militaire pour les années 2024 à 2030 et portant diverses dispositions intéressant la défense"
author: ["Jacques, Jean-Michel","Chenevard, Yannick","Saint-Pasteur, Sébastien"]
issued: 2025-09-30
publisher: "Assemblée nationale, commission de la défense nationale et des forces armées"
link: "https://www.assemblee-nationale.fr/dyn/opendata/RINFANR5L17B1890.html"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
report-number: "Rapport d’information n°1890"
---

# Rapport d’information sur l’application de la loi n° 2023-703 du 1 er août 2023 relative à la programmation militaire pour les années 2024 à 2030 et portant diverses dispositions intéressant la défense

**Provenance.** Read§V.B.1, printedpp.60–62 in official PDF/HTML. Writer checked the operational paragraph after delegated discovery. Other edition: https://www.assemblee-nationale.fr/dyn/17/rapports/cion_def/l17b1890_rapport-information.pdf.

**Who is behind it.** Parliamentary implementation review drawing on ANSSI interviews, with institutional authority but no disclosed operation-level dataset. It repeats agency operational claims rather than independently verifying each execution.

## Facts

- The report states "Deux autorisations pour des campagnes de redirection DNS" were implemented in 2025 (p.62). Parliamentary account as of September 30, 2025, attributed in context to ANSSI briefing; the sentence also discusses marker-detection campaigns, which are a separate mechanism. ^f1
- It says domain blocking was used twice: "La première fois a été un échec ; la deuxième utilisation a été plus concluante" (p.62). Reported qualitative outcomes; no incidents, elapsed times, domains, error mechanism or measured effects supplied. ^f2
- Later ARCEP reporting instead describes one 3-domain operation and one proposal cancelled before provider transmission, with no other notified blocking in 2025 ([[ARCEP Activity Report 2026 - ANSSI DNS operations in 2025]]). Exact later-source anchor: "Elle a été annulée avant transmission" (ARCEP 2026, p.73). This comparison is reader-identified; the sources do not publicly reconcile their labels. ^f3

## Views

- The rapporteurs characterize ANSSI’s framework as effective (p.62) based on described uses and broader OIV-security evidence. Their confidence is qualitative; the isolated two-use statement is not a controlled effectiveness result. ^v1

## Summary

This parliamentary report supplies an unusually candid qualitative statement: one use of domain blocking failed and a second was more conclusive. It also describes two DNS-redirection campaign authorizations as implemented during 2025. Those claims are useful evidence of what the legislature was told at the time, including a reported failure, but the paragraph does not identify incidents or explain the endpoint behind “more conclusive.”

The source’s operational wording should remain visible because it does not align straightforwardly with the later supervisor report. ARCEP’s 2026 account says two redirection operations were notified during 2025, one involving three domains and the other cancelled before provider transmission, with no notified use of other listed domain measures. ANSSI’s own later report counts one detected threat requiring use. These could reflect different stages, counting units or terminology, but the available documents do not establish which explanation is correct.

The report also contains counts for network/system collection and marker detection. Those are separate powers and cannot be added to a DNS-blocking total. Its broad positive assessment of the framework is parliamentary judgment informed by testimony, not a public register certifying two successful removals or giving an agency-wide response-time distribution.

## Key numbers

As-of September 30, 2025: two described DNS-redirection authorizations; two described blocking uses, one failure/one more conclusive (^f1–f 2). Preserve source wording and contradiction.

## Methods and limits

Interview-based retrospective account. No disclosed orders or operation crosswalk; effects and exact years of the two blocking uses are not separately specified beyond the surrounding 2025 discussion.

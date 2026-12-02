---
type: "source"
kind: "report"
title: "Doppelgänger: Interne Details zu russischer Desinformationskampagne. Teil 2 – Vollanalyse"
author: ["Bayerisches Landesamt für Verfassungsschutz"]
issued: "2024-08-12"
publisher: "Bayerisches Landesamt für Verfassungsschutz"
link: "https://www.stmi.bayern.de/media/presse-und-medien/news/2024/240812-baylfv-vollanalyse-doppelgaenger-teil-2.pdf"
accessed: "2026-10-19"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Influence-operation reach and AI adoption"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Doppelgänger: Interne Details zu russischer Desinformationskampagne. Teil 2 – Vollanalyse

**Provenance.** Original Bavarian intelligence technical report, retrieved from the Bavarian Interior Ministry's official PDF mirror after the former agency URL returned 404. Found through EU DisinfoLab's reach hub. The [official launch announcement](https://www.stmi.bayern.de/news/detail/halbjahresbericht-zum-verfassungsschutz/) is dated August 12, 2024. This note concerns the retrieved Ministry edition; later revisions were not compared. Full text: Doppelganger internal details - Bavarian full analysis 2024 - Full text.

**Who is behind it.** Bavaria's domestic intelligence agency reports technical forensic analysis conducted in coordination with Germany's federal domestic intelligence agency (p. 5). It has direct infrastructure evidence unavailable to many open-source researchers and an institutional counterintelligence mandate. The extraction and validation of the underlying private server data are not independently reproducible from the report alone.

## Facts

- The production data cover May 2023–July 2024: "In diesem Zeitraum wurden insgesamt 7.983 Kampagnen erstellt" (p. 31). Original forensic observation, reported August 2024. Here a campaign means an entry in Keitaro software for an individual information item (pp. 30–31), not 7,983 separate whole influence operations or 7,983 people. ^f1
- The click window is shorter: "Die Klickstatistiken erstrecken sich über einen 250-tägigen Zeitraum und beginnen mit dem 1. November 2023" (p. 32). The agency says Keitaro automatically deleted older click data. Original forensic observation as of July 2024; May 2023 is not the start of the measured-click series. ^f2
- Within that click window, the report states "insgesamt 828.842 Klicks" (p. 33). Original server click count, not platform impressions, unique humans or verified authentic engagements. The conclusion also describes over three quarters of a million users (p. 37), but gives no deduplication procedure establishing that the click total is a unique-person count. ^f3
- Operator tests also generated click-statistic entries: "russischen IPs als erster Eintrag in den „Klick“-Statistiken" (p. 12). Original forensic observation as of July 2024. Keitaro also stored indicators of real users versus bots (p. 34), but the report gives no clearly explained authenticity-adjusted version of the 828,842 total. ^f4
- The concluding scope is "zwei „Doppelgänger“-Servern im Zeitraum Mai 2023 bis Juli 2024" (p. 37); the report warns that it illuminates only part of the wider operation (p. 38). Original observation, August 2024 edition; not a campaignwide global reach census. ^f5

## Views

- BayLfV infers likely LLM use in content analysis from topicality and workflow scale (p. 37); this is an analytical inference, not a provider-confirmed model log or experimental attribution of the click total to AI. No numerical Breakout Scale category or measured belief/vote effect is given. ^v1

## Summary

The report offers a rare server-side perspective on Doppelganger distribution. It reconstructs two Keitaro traffic-management instances used for Facebook and X, describes operator access, content-routing infrastructure and the creation of information-item campaign entries, and reports the clicks those systems recorded. Its major measurement contribution is a count of 828,842 clicks in a 250-day series beginning November 1, 2023. The broader production dataset spans May 2023–July 2024 and contains 7,983 software campaign entries. Those observation windows must be kept separate.

Clicks are further along a distribution chain than published posts but still differ from unique people, attention, agreement or votes. The report itself shows operators testing links and notes that user/bot characteristics were logged. It does not disclose a transparent deduplication or authenticity filtering calculation for the headline click total. Its concluding user shorthand should therefore be preserved as the agency's wording rather than converted into an independently verified audience population. The two-server boundary also prevents extrapolation to the whole network.

## Key numbers

- 7,983 Keitaro campaign entries, May 2023–July 2024 (f1).
- 828,842 clicks over 250 days beginning November 1, 2023 (f2–f3).
- Two servers; broader infrastructure remains outside scope (f5).

## Methods and limits

Technical forensic analysis of operator infrastructure, with some examples and plots published. No raw complete dataset, independent audit, unique-human denominator, click-to-belief linkage, causal AI contribution or electoral effect. Country values inside image-only charts are not transcribed here. Listed legitimate news sites are destinations or borrowed content, not by themselves proof of complicity.

---
type: "source"
kind: "post"
title: "Сбой Nopaper 11-12 октября: причины, восстановление и меры по защите от повторения"
author: ["Nopaper"]
publisher: "Nopaper"
link: "https://nopaper.ru/news-and-updates/servis-vosstanovlen"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre outages and downstream service restoration"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Сбой Nopaper 11-12 октября: причины, восстановление и меры по защите от повторения

**Provenance.** Customer's own retrospective, found through Russian-language recovery searches and read fully in helper text 9d6458867bad089a.txt. No publication date was displayed; event dates identify the incident, not publication. The initial research pass deferred full reproduction; see the dated full-text pass below.

**Who is behind it.** Nopaper operates the document service and explains its outage to customers. It has direct operational access and a retention incentive. Its allegations about Timeweb allocation and a backbone failure have not been checked against those providers' records.

## Facts

- Nopaper says its Yandex-hosted service "оставалась стабильной" after the October 8 Sasovo shutdown (Как развивались события; as of its retrospective on October 11–12, 2026; original customer account). ^f1
- It dates service loss to October 11 "в 6:00 МСК", after the Vladimir attack; it says its main infrastructure was there (same section; original). This is a customer outage time, not an exact strike time. ^f2
- It says the intended automatic Novosibirsk failover failed because Timeweb "не выделил запрошенные и ранее подтвержденные мощности". Capacity had been additionally requested October 8; services instead ran on Rostelecom infrastructure in the Urals (same section; original customer allegation). ^f3
- It attributes "более 20 часам" of downtime to a backbone incident between Novosibirsk and the Urals (same section; original attribution; no carrier log supplied). ^f4
- It dates restored service to October 12 "в 16:00 МСК" (same section; original). These endpoints span **34 hours**, while its opening summary says "около 30 часов". Preserve the discrepancy rather than rounding the endpoints to match. ^f5
- It says all data were recovered "без потерь"; prior arrangements included real-time backup synchronization at Timeweb in Novosibirsk and additional geographically separate Ural copies (Что произошло / Что было сделано заранее; original customer claims, as of the retrospective). No transaction audit or replica-lag log is supplied. ^f6

## Views

- Nopaper plans another Ural site and greater geographic and provider separation. This is a proposed improvement, not an implemented or exercised three-site guarantee. ^v1

## Summary

A surviving backup did not produce the planned automatic recovery: destination capacity was unavailable, and a communications problem delayed the alternative route. The account connects customer outage and return times to specific recovery dependencies while claiming no data loss.

## Key numbers

- Opening estimate about 30 hours versus 34 hours calculated from October 11, 06:00 to October 12, 16:00 MSK; more than 20 hours attributed to the backbone problem (f4–f5).

## Methods and limits

Retrospective self-report. No independently verified restoration probe, signed capacity reservation, network incident identifier, restore completion log or recovery-point measurement. Retaining the author's contradictory duration is essential. Data preservation is a narrower claim than continuous availability.

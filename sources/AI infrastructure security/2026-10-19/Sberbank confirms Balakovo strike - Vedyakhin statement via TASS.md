---
type: "source"
kind: "article"
title: "Сбербанк подтвердил атаки на ЦОД"
author: ["Редакция сайта ТАСС"]
issued: "2026-10-14"
publisher: "TASS"
link: "https://tass.ru/proisshestviya/28212209"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre outages and downstream service restoration"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Сбербанк подтвердил атаки на ЦОД

**Provenance.** Read the complete TASS dispatch on the web; helper fetch failed HTTP 403. Original reporting of First Deputy Chairman Alexander Vedyakhin's remarks to journalists, reached through The Moscow Times.

**Who is behind it.** Russian state news agency transmitting an affected state-controlled bank's claim. Both have incentives to emphasize continuity; neither public telemetry nor a damage report is provided.

## Facts

- Vedyakhin confirms "факт атаки на центр обработки данных" at Balakovo, Saratov region (main quotation; October 14, 2026; original interview report). The page's displayed 06:45 has no timezone verified here and must not be converted into a strike time. ^f1
- He says "все системы и все сервисы Сбербанка работают штатно и без сбоев" (same quotation, same date; original operator statement). This is a continuity assertion, not a measured recovery interval or a specific GigaChat test. ^f2
- He adds "Никто из сотрудников не пострадал" (same quotation; same date; original claim). ^f3

## Views

- No recovery mechanism, repair forecast or engineering protection assessment is disclosed. ^v1

## Summary

The bank acknowledges an attack while asserting normal operation. That establishes what management said, without resolving the concurrent user complaints reported elsewhere.

## Key numbers

- October 14 statement; no outage start or restoration endpoint supplied.

## Methods and limits

Directly attributed interview reporting, not bank telemetry. No conclusion about hardware, electricity, cooling, failed-over workloads or data loss follows from the continuity claim.

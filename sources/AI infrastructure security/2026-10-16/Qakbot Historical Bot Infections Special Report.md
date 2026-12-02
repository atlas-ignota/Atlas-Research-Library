---
type: "source"
kind: "post"
title: "Qakbot Historical Bot Infections Special Report"
author: ["The Shadowserver Foundation"]
issued: "2023-09-08"
publisher: "The Shadowserver Foundation"
link: "https://www.shadowserver.org/news/qakbot-historical-bot-infections-special-report/"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Botnet and malware takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Qakbot Historical Bot Infections Special Report

**Provenance.** Original notification/dataset account, linked from DOJ victim guidance. Read the fetched September 8 article, including measurement caveats and notification channels.

**Who is behind it.** Nonprofit supporting the FBI's operation and distributing acquired victim data. Primary on its own notification service, but its dataset is FBI-acquired attacker history; it is not independent endpoint validation.

## Facts

- Dataset covers "July 2019 to August 2023" and records over 700,000 discrete infections across 230 countries (opening dataset paragraphs). Original description of FBI-acquired historical records as of September 8, 2023, not simultaneous active hosts or verified cleans. ^f1
- Reports were scheduled overnight September 7 to "201 nCSIRTs in 175 countries and territories" and affected subscribed networks; over 8,000 organizations were subscribed, covering more than 59% of US IPv4 space (notification bullets and dissemination paragraph). Original service/routing account as of September 8, 2023; recipient organizations and address-space coverage are not notified-person or cleanup percentages. ^f2
- The article warns that "multiple Qakbot infections" can be associated with one IP address and some records likely reflect researchers or sandboxes (measurement-caveat paragraph). Original dataset caveat as of September 8, 2023. ^f3
- It states that the ordinary traffic-based follow-up "will not be possible" after deletion (third paragraph), and directs recipients to investigate secondary malware and lateral movement (Secondary Malware Infections). Original operator reporting limitation/advice as of September 8, 2023. ^f4

## Views

- Shadowserver recommends broad local incident response because Qakbot delivery and coexistence with other malware can leave compromise after its own removal. This is a scoped-cleanup warning, not evidence that the uninstaller damaged other software. ^v1

## Summary

Deleting the component that beacons to a sinkhole removes a familiar notification and follow-up channel. Shadowserver therefore distributed historical bot records recovered by the FBI, with IP addresses and metadata for network owners to identify systems locally. The article documents a substantial notification intermediary network, including national CSIRTs and direct subscribers, plus access to backdated reports for later registrants.

Those are useful adoption and staffing facts: remote intervention still needs intermediary organizations and local defenders to find affected endpoints and assess secondary compromise. The dataset spans more than four years and can include multiple infections behind the same address, changing addresses and security research systems. Its 700,000 records are not a population of 700,000 confirmed cleans. The historical interval also differs from the September 2022–June 2023 interval in the warrant affidavit; the two descriptions must remain separately attributed.

This source supplies neither a matched post-operation scan nor a notice receipt rate. Its account that live Qakbot infections were deleted is an operation-partner statement. The reach of Shadowserver reports, the reach of the uninstaller and the number of owners who completed local remediation are different quantities.

## Key numbers

- Over 700,000 historical discrete infection records, 230 countries, July 2019–August 2023 (^f1).
- 201 national CSIRTs in 175 countries/territories, over 8,000 direct subscribers; over 59% US IPv4 address space (^f2).
- Confirmed removals/known infected and delivered-owner receipt rate: absent.

## Methods and limits

Primary description of retrospective attacker data and report dissemination, not independent before/after endpoint scans. Geographic maps are IP-based; no chart-derived totals used here. Distinguish scheduled distribution from evidence of downstream receipt/action.

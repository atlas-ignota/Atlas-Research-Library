---
type: "source"
kind: "report"
title: "TARGET Services incident of 27th February 2025 - Post-mortem Report"
author: ["European Central Bank"]
issued: "2025-11-07"
publisher: "European Central Bank"
link: "https://www.ecb.europa.eu/press/intro/publications/pdf/ecb.miptopical251107.en.pdf"
accessed: "2026-10-19"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Payment and settlement infrastructure outages and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# TARGET Services incident of 27th February 2025 - Post-mortem Report

**Provenance.** Original public 36-page post-mortem, found on the ECB publications index. Read the executive summary, substantive report and action list, and inspected relevant timeline entries. This is the Market Infrastructure Board/operator review, not a separately authored independent audit. Lagarde's 7 November 2025 letter to Markus Ferber says vendor-specific references were redacted and that findings would enter T2S's forthcoming annual external audit. Publication day is verified by the ECB index and that letter. Full text: TARGET Services 27 February 2025 - post-mortem report - Full text.

**Who is behind it.** ECB/Eurosystem, relying on operating central banks (4CB), market feedback and the hardware vendor's incident analysis. It is authoritative operational evidence but is the operator's review of its own failure. The vendor is unnamed and its claim that the failure had never previously occurred worldwide is not independently verified here.

## Facts

- **T2S onset:** the first communication disruption shortly after 08:00 affected "T2S only"; instructions already inside the settlement engine initially continued processing (section 2, p. 2). Annex I, pp. 18-19 identifies the A2A problem as beginning at "08:07". As of 27 February 2025; original operator account, distinguishing messaging degradation from a fully stopped settlement engine. ^f1
- **T2 onset:** similar inbound/outbound message issues began "Shortly after 10:00" (section 2, p. 2). Annex I, p. 18 places T2 A2A processing stopping at "10:15". As of 27 February 2025; original timeline. ^f2
- **Recovery start:** site recovery began at "15:35" after approval by both services' crisis managers (sections 2 and 5.1, pp. 3, 7). As of 27 February 2025; original operator account. This is the start of recovery work, not outage onset. ^f3
- **Service resumption:** checks and failover finished "shortly after 18:00", when system operations resumed (section 2, p. 3). As of 27 February 2025; original account. The separate June operational presentation gives 18:10 for T2; Annex I, p. 26 says T2S communication channels opened at "18:20". ^f4
- **Cause found:** the executive summary attributes the failure to "two redundant Ethernet ports" on a storage control unit, whose simultaneous failure prevented automatic fault isolation (unnumbered executive summary, PDF p. 2). As of November 2025; ECB's account of vendor analysis. Initially suspected DB2 software trouble delayed failover because software faults were thought replicable across sites. This report identifies a hardware failure, rather than a cyberattack. ^f5
- **Rejected messages:** T2 recorded "11,898" rejected messages, mainly pacs.008 and pacs.009, after some queues failed to close and old messages reached the recovering system before its business-day clock updated (4.2.1, pp. 5-6). As of the incident day; original count of messages, not a count of permanently lost customer payments. ^f6
- **T2S outcomes:** volume settlement efficiency fell to "90.1 %", versus a 2024 average of 94.4%; value efficiency fell to "83.5%", versus 97.7% (6.2, p. 12). As of 27 February 2025; original operator text, not values inferred from flattened charts. ^f7
- **Contingency endpoint:** the last very critical ECONS II payment completed at "16:33" (5.2.4, p. 9). As of the incident day; original account. Collateral arrangements dependent on unavailable T2S delayed some very critical payments; contingency activation is therefore not their completion time. ^f8
- **A separate contractual target missed:** the 60-minute site-recovery RTO "could not be met" because extra disk-storage/data-integrity checks were required (5.1, p. 7). As of the incident day; explicit operator finding about its technical recovery activity, distinct from the PFMI's two-hour disruption-to-resumption objective. ^f9

## Views

- The ECB recommends aligning T2/T2S failover decision authority and considering joint crisis calls. It estimates unilateral technical authority could have started recovery about 30 minutes earlier (5.1, p. 7; 8.1, p. 16). This is an operator counterfactual, with no confidence interval. ^v1
- The report recommends stronger monitoring, more ECONS II concurrent-user capacity, collateral backup plans and tests with T2S unavailable, clearer critical-payment categories, guidance for longer outages, and earlier advice about sending messages (pp. 3, 8-11, 16-17; Annex II). It treats these as improvements, not demonstrations of later recovery performance. ^v2

## Summary

A storage fault initially appeared as database-buffer trouble. T2S messaging was affected first, then T2; operators attempted software remedies before identifying the hardware fault and switching sites. Extra integrity checks extended the recovery procedure. The report records restoration in the early evening, with customer and interbank payment cut-offs subsequently extended to 23:00 and midnight and T2's business-date change occurring at 01:12 (p. 6). Those later scheduling endpoints should not be called the time ordinary processing first returned.

Contingency payment processing was useful but constrained. ECONS II access suffered under roughly 800 active U2A users, and some liquidity provision depended on collateral mobilisation through the unavailable T2S. Consequently, opening contingency processing did not establish that all very critical payments had been completed. The report also describes downstream salary/pension crediting delays to the next calendar day and suspended CLS payouts, despite broadly comparable aggregate T2 daily volume and value (pp. 11-12).

**Duration inconsistency:** the executive summary says T2 and T2S were unavailable approximately ten and eight hours respectively (PDF p. 2). The detailed chronology instead has T2S affected shortly after 08:00, T2 after 10:00, and recovery around 18:00. The June T2 operational presentation gives T2 10:15-18:10. The headline durations appear transposed relative to these endpoints; no correction was found. Retain the documented endpoints and this inconsistency rather than silently adopting either headline.

**Two-hour result:** ordinary T2/T2S processing did not resume within two hours of their documented disruptions. This is an elapsed-time inference from f1-f4, not a regulator's legal compliance finding. Contingency activation and same-day aggregate settlement do not establish achievement of that separate recovery objective. The source also explicitly admits missing its distinct 60-minute technical recovery RTO (f9).

## Key numbers

- T2 disruption-to-resumption roughly eight hours using 10:15-18:10 in the June presentation; complete settlement interruption there is 11:45-18:10. T2S messaging disruption roughly ten hours from 08:07 to channels reopening at 18:20 (about 10h13m, calculated); these calculations explain the headline inconsistency.
- 11,898 rejected T2 messages: p. 6. T2S efficiency 90.1% by volume and 83.5% by value: p. 12.
- 60-minute contractual technical RTO missed: p. 7; last very critical contingency payment 16:33: p. 9. These measure different processes.

## Methods and limits

- Operator/vendor reconstruction plus participant feedback; no vendor forensic report or independent audit reproduced. Timeline/table extraction can misalign entries; no action-status/deadline pair or chart point is inferred from flattened tables here.
- Executive-summary ten/eight-hour labels conflict with the detailed service timeline. Annex II statuses are the report's snapshot, not independently verified completion as of October 2026. Subsequent completion claims are recorded in the annual-report note.

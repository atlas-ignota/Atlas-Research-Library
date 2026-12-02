---
type: "source"
kind: "standard"
title: "NPRR1238: Voluntary Registration of Loads with Curtailable Load Capabilities — PUCT Report"
author: ["Electric Reliability Council of Texas"]
issued: "2025-07-31"
publisher: "ERCOT"
link: "https://www.ercot.com/files/docs/2025/08/05/1238NPRR-39-PUCT-Report-073125.docx"
report-number: "NPRR1238"
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NPRR1238: Voluntary Registration of Loads with Curtailable Load Capabilities — PUCT Report

**Provenance.** Original final PUCT report and proposed amended text fetched and read for deployment, disconnection, registration and testing. Status cross-checked against current Section 6 (August 28, 2026), whose VECL deployment provision remains boxed pending implementation in the file retrieved October 15.

**Who is behind it.** ERCOT's stakeholder/PUCT-approved protocol revision for voluntarily registered early-curtailable loads. It predates SB6 implementation and is a separate mechanism. Approval and implementation are distinct.

## Facts

- The report records July 31, 2025 approval but an effective date "Upon system implementation" (cover summary). The current Section 6 still says to insert the VECL deployment paragraph "upon system implementation" (current §6.5.9.4.1 box). As of October 15, 2026 retrieval; original records, not proof about unreported internal software. ^f1
- Approved §6.5.9.4.1(2) uses PRC below 3,100 MW, not projected to recover in 30 minutes following Non-Spin deployment, for XML instructions through the QSE. Response is required "not to exceed 30 minutes" from the ramp-period start (§(2)(c)–(d)). As of approved text; original conditional rule. ^f2
- On failure to comply, "ERCOT may instruct the applicable TO to remotely disconnect the VECL"; a co-located load can instead be disconnected on ERCOT instruction to its QSE (§(2)(e)). No independent fixed switching-latency number is supplied for that backstop. As of approved text; original conditional rule. ^f3
- Registration requires telemetry and "point-to-point data verification"; ERCOT may request a transition plan including cutover testing (§16.20(6)(a), (f)). These requirements do not document completed tests. As of approved text; original conditional rule. ^f4

## Views

- ERCOT's justification is that a large load already curtailed before firm shed should not inflate the utility's remaining shed obligation (report justification). Voluntary registration creates an enforceable early-response duty and a remote-disconnection backstop, not a free-standing power to cut any data center for any reason. ^v1

## Summary

NPRR1238 contains a detailed approved remote-disconnection enforcement backstop. It creates Voluntary Early Curtailment Loads, which agree to reduce before ordinary firm load shed and can be excluded from the utility obligation that would otherwise assume they remain connected. ERCOT would deploy them by XML message when reserve conditions meet the approved trigger, and the QSE would immediately pass the instruction to the customer for a maximum 30-minute response.

The protocol includes an enforcement path if the load refuses or fails to reduce. ERCOT can direct the transmission operator to disconnect it remotely. If the load is co-located with an ERCOT resource, ERCOT can instead instruct the QSE, which must ensure prompt disconnection. Recall also passes through ERCOT, and the approved text limits the return ramp to avoid a sudden demand jump. Registration identifies the representative and requires telemetry verification; ERCOT may require a plan covering transition and cutover testing.

The decisive limitation is implementation status. The final 2025 report says effectiveness occurs on system implementation, and the latest published Section 6 retrieved in this session still puts VECL deployment inside an implementation box. The October 2026 workshop describes the category but that description alone cannot override the formal status marker. No public completed VECL deployment, remote backstop activation or cutover-test outcome was found. A library answer should therefore distinguish the approved authority/design from demonstrated operation.

## Key numbers

- Trigger: PRC <3,100 MW with specified 30-minute recovery forecast; maximum 30-minute response (§6.5.9.4.1(2), f2).
- Status remains implementation-dependent in the August 28, 2026 Section 6 retrieved October 15 (f1).

## Methods and limits

Final report and relevant current protocol paragraphs read directly. [Current Section 6](https://www.ercot.com/files/docs/2024/06/28/06-082826_Nodal.docx); [current protocols landing page](https://www.ercot.com/mktrules/nprotocols/current); [revision record](https://www.ercot.com/mktrules/issues/NPRR1238). No implementation notice or deployment/test report found in targeted searches. XML is a message format, not evidence of authentication, authorization or resilience against forgery.

---
type: "source"
kind: "paper"
title: "Cleaning Up the Internet of Evil Things: Real-World Evidence on ISP and Consumer Efforts to Remove Mirai"
author: ["Cetin, Orcun","Ganan, Carlos","Altena, Lisette","Kasama, Takahiro","Inoue, Daisuke","Tamiya, Kazuki","Tie, Ying","Yoshioka, Katsunari","van Eeten, Michel"]
issued: 2019
publisher: "Proceedings 2019 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2019.23438"
doi: "10.14722/ndss.2019.23438"
accessed: "2026-10-14"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cleaning Up the Internet of Evil Things: Real-World Evidence on ISP and Consumer Efforts to Remove Mirai

## Provenance

Imported from `dot escher 2026-10-14/Cleaning Up the Internet of Evil Things - Quarantine Efficacy and Observability.md`; [checked edition](https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_02B-2_Cetin_paper.pdf): NDSS 2019 proceedings, 15-page PDF; observations June 2017-April 2018. Codex-1 read the cited original passages. Root checked study procedure, Table III, tracking definition, long-term follow-up and limitations in the primary PDF/text. The dot previously read the complete paper; this pass samples its two central fact blocks, not raw data.

## Who is behind it

Delft, Yokohama National University and NICT researchers collaborated with the evaluated European ISP. NWO and NICT WarpDrive funding is acknowledged (p.14). Direct measurement expertise and privileged ISP access; the delivery setting is one cooperating provider.

## Facts

- Of 220 participants in the two main stages, 97 were observational and 123 were "randomly assigned" across quarantine, email and control groups of 40, 40 and 43 (section IV-C, p.5). Original study, November 2017-April 2018 trial; not 220 randomized participants. ^f1

- Table III reports "92%" clean with quarantine plus notification, compared with 77% email and 74% control; median infection times are respectively 26, 74 and 66 hours (p.8; section V-A specifies the 14-day endpoint). Original trial, November 2017-April 2018; disappearance is the operational cleanup measure, not an on-device attestation. ^f2

## Views

Cetin and colleagues recommend ISP quarantine because its measured package outperformed untreated customers, while warning that provider incentives impede adoption. This is stronger evidence for this intervention at this ISP than for transport to persistent malware or AI workloads; no numerical forecast confidence is supplied. ^v1

## Summary

The study evaluates an ISP response to Mirai using an observational cohort followed by a randomized comparison. Its most useful result is that quarantine coupled with a notification performed better than the untreated condition, while email alone did not show a statistically distinguishable improvement. The control matters because substantial disappearance happened without notification. Counting all observed cleanup as an intervention benefit would therefore exaggerate its effect.

Researchers linked abuse reports to subscriber identities and followed infection signals through additional network vantage points. They explicitly acknowledge that passive observations substantiate infection more directly than cleanup. The extended observation window reduces an important source of false cleanup classifications, but does not make network silence an exhaustive device inspection. Similarly, the five-month follow-up concerns the historical cohort; its denominator must be retained rather than silently changed to a subset of successfully cleaned devices.

The work supplies a concrete comparison design for provider intervention, including a contemporaneous control and later observation. The dot analysis reasonably proposes borrowing this design for response research. That transfer is an analyst suggestion: differences in persistence, migration and observability mean these Mirai percentages cannot directly forecast successful cessation of autonomous AI workloads. The delivery mechanism and its notification content were bundled, limiting attribution to either component alone.

## Key numbers

- 220 total across observational/randomized stages; randomized n=123 split 40/40/43 (p.5; f1).
- 14-day cleanup: quarantine 92%, email 77%, control 74%; corresponding median infection times 26/74/66 hours (Table III, p.8; f2).

## Methods and limits

- Single cooperating ISP; nonpersistent Mirai; passive-network cleanup definition. Wording changes are compared across different periods rather than independently randomized. Table III lists business cleanup as 58% while section V-D prose says 55%; that unrelated discrepancy is retained as unresolved, not averaged.

## Source check

- Retained the 123 randomized versus 97 observational distinction.
- The extended historical follow-up says 5 of 97 customers; the abstract uses looser wording about remediated customers. No new reinfection percentage is promoted as a verified fact here.
- Bibliography helper normalizes the first authors without diacritics; the PDF displays Orcun Cetin/Carlos Ganan with diacritics.

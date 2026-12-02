---
type: "source"
kind: "post"
title: "PlugX worm disinfection campaign feedbacks"
author: ["Sekoia TDR Team"]
issued: "2024-12-26"
publisher: "Sekoia"
link: "https://www.sekoia.com/blog/plugx-worm-disinfection-campaign-feedbacks"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Court-authorized remote malware removal","Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PlugX worm disinfection campaign feedbacks

**Provenance.** Operator's end-of-campaign technical account, found through the PlugX warrant and citation chasing. Read fetched article body and result definitions; navigation and site comments excluded.

**Who is behind it.** Commercial security company that designed and operated the sinkhole/disinfection service with French authorities. Direct access to dispatch logs, with an incentive to portray its own work favorably; not an independent evaluator.

## Facts

- **Dispatch count.** Sekoia reports "59,475 disinfection payloads" sent to 5,539 IP addresses (PlugX worm disinfection campaign results). Some addresses received hundreds; authors suggest VPN/satellite exits as an explanation. Original operational count as of December 26, 2024; not confirmed-clean unique machines. ^f1
- **What the result database records.** It saves recipient IP, triggering rule and timestamp; matching beacons receive a short deletion payload (From theory to practice). Exact scope anchor: "which IP address received the payload". No post-deletion acknowledgement or file/service-health check is described. Original procedure as of December 26, 2024. ^f2
- **Safer scope chosen.** "only the first method" was used (From theory to practice): native host self-deletion rather than custom code to clean attached USB drives, selected to avoid side effects. Original operator account as of December 26, 2024. ^f3
- **Participation funnel.** "34 countries" requested simple sinkhole logs; 22 expressed interest and 10 reached legal frameworks/operations (results). Countries were not the most infected; some authorized only particular networks. Original counts as of December 26, 2024. ^f4

## Views

- Sekoia presents this as a proof of concept for nationally authorized disinfection, and credits the Paris prosecutor and Gendarmerie for enabling trusted legal coordination (results/conclusion). No formal confidence or comparative safety rate. ^v1

## Summary

Sekoia built a portal for national responders to see geolocated infection telemetry and select an IP address, CIDR or country for deletion. When a subsequent beacon matched a rule, the sinkhole sent the native self-delete payload and recorded the dispatch. The design demonstrates a practical interface between legal scope and a narrow technical intervention. It does not describe a completion receipt from a clean host.

The counts show a much narrower achieved deployment than the global infection population might suggest. Many countries requested evidence but fewer proceeded to a legal framework; some selected only specific networks. The platform sent many more payloads than the number of distinct public addresses reached. Those addresses can represent multiple hosts or repeated connections, so neither 59,475 nor 5,539 is a confirmed-clean machine numerator.

All participants selected the host-only method to limit side effects. The companion April analysis explains the tradeoff: this avoids more intrusive code that restructures USB directories, while leaving infected removable media capable of reintroducing the worm. This is a documented scope choice, not a measured collateral incident or an assurance that every legitimate service was unchanged. The article discloses dispatch records and participation friction, but no independent endpoint audit, stable machine inventory, matched denominator, complaint rate or owner-notice receipts.

## Key numbers

- 59,475 payload dispatches; 5,539 public IP addresses (^f1).
- 34 countries requested logs → 22 interested → 10 with legal frameworks/operations (^f4).
- Confirmed-clean fraction: unavailable; payload/IP counts cannot supply it.

## Methods and limits

Self-reported rule/dispatch database. Multiple dispatches and IP-to-host ambiguity prevent host-rate inference. Historical global IP telemetry from the April work is a different time/scope population and must not be used as this operation's denominator.

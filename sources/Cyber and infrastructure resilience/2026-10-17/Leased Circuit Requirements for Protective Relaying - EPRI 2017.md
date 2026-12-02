---
type: "source"
kind: "report"
title: "Leased Circuit Requirements Summary for Protective Relaying"
author: ["Electric Power Research Institute"]
issued: "2017"
publisher: "Electric Power Research Institute"
link: "https://restservice.epri.com/publicdownload/000000003002009785/0/Product"
report-number: "3002009785; May 2017"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Leased Circuit Requirements Summary for Protective Relaying

## Provenance
EPRI Technical Update 3002009785, May 2017, read completely from the publisher's four-page PDF. Found while tracing copper/TDM retirement and utility teleprotection requirements. No DOI/arXiv identifier found.

## Who is behind it
EPRI is an electric-power research organization funded substantially by utility members. This short industry technical update reports utility/carrier practice and transition concerns; no surveyed sample or independent carrier audit is supplied. Vendor/carrier future-product statements are prospective, not established delivery.

## Facts
- EPRI reports leased circuits commonly supplement utility-owned PLC, microwave and fibre on BES lines; on some non-BES lines they are the "only means of teleprotection" (PDF p.1, Past Practice). Original 2017 industry account, read 2026-10-17; not a quantified coverage survey. ^f1
- The transition includes "retirement of the copper wire cables and replacement with fiber optics" (PDF p.2, Current Situation). EPRI reports utilities receiving analog/TDM sunset/disconnection notices and difficulty ordering replacements. Original historical industry report, May 2017; it does not establish a 2026 national retirement deadline. ^f2
- CenturyLink's planned replacement offering would require equipment "in the substation control house along with dc power" (Recommendations, PDF p.2). Original carrier plan repeated by EPRI in May 2017; delivery and the DC-source arrangement were not verified. This identifies a possible local power dependency, not proof of a shared installed station battery. ^f3
- Tables 1–2 reproduce [IEEE 487-2015](https://ieeexplore.ieee.org/document/7172981) service types and performance classifications, including service required before, during and after a power fault (PDF p.2). Exact classification phrase: "Non-interruptible service performance". Repeats IEEE 487-2015, not independently reread here; no direct claim of present carrier compliance. ^f4

## Views
- EPRI recommends asking each carrier about sunset dates, high-voltage protection, fault-time service class, guaranteed committed information rate under all loading conditions, and downstream local-exchange carriers (PDF pp.2–3). Its reasoning is that ordinary broadband service terms do not specify the needed protection behavior. ^v1

## Summary
This update records the market transition behind replacement of utility protection circuits. Utilities historically leased analog tones or digital TDM circuits, often over copper telephone entrances, alongside private fibre, microwave or PLC. Some non-BES applications relied solely on the leased service. These circuits were engineered for more than ordinary data transport: ground-potential rise during a power fault could threaten both personnel safety and continued communications, requiring appropriate isolation and service classification.

EPRI reports two overlapping pressures. A change to an older grandfathered installation could trigger a requirement for modern high-voltage protection or fibre entrance. Separately, carriers were withdrawing legacy analog/TDM services and moving to packet networks. Continued availability and pricing were case-specific. The report does not show that a particular carrier ended every copper protection circuit by a fixed later date.

Migration can shift physical dependencies as well as packet timing. The planned carrier termination equipment would require space within the substation and DC power; the source does not establish which battery would supply it. Redundant contracted services therefore need inspection for common local power, entrances and intermediate carriers. Carrier Ethernet or MPLS labels do not by themselves establish noninterruptible fault-time performance or a guaranteed worst-case information rate.

The report's practical questions are useful procurement leads, while its 2017 market and planned-product statements should remain dated. No false trip, failed trip or successful malicious manipulation is measured in this update. Those consequences require the protection scheme and channel implementation described in the accompanying technical papers and field-event notes.

## Key numbers
- May 2017 publication; report 3002009785. No carrier retirement total, current service inventory or outage rate adopted.

## Methods and limits
Short technical/market summary; claimed delivery of a product expected later in 2017 was not verified. IEEE classifications are repeated, not primary legal or standards text. No extrapolation to current carrier contracts.

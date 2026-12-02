---
type: "source"
accessed: 2026-10-16
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Exploring IEEE Std. C37.120-2021 Guide for Protection System Redundancy for Power System Reliability"
author: ["Deronja, Alla","Joseph, Melvin Moncey","Donahoe, Kevin","Kifle, Addis","Palmer, Craig","Patel, Manish","Piñeros, Juan","Ward, Solveig","Ware, Don"]
issued: "2024"
publisher: "IEEE PES Power System Relaying and Control Committee; Western Protective Relay Conference"
link: "https://www.pes-psrc.org/kb/report/121.pdf"
tier: 1
---

# Exploring IEEE Std. C37.120-2021 Guide for Protection System Redundancy for Power System Reliability

## Provenance
PSRC working group C48's eight-page summary of the IEEE guide, found through redundancy searches. Read the complete extracted paper. WPRC's 2024 archive lists its October 24 presentation; the guide itself was not obtained. No DOI shown or located. Other copy: [WPRC archive](https://wprcarchives.org/wp-content/uploads/2025/04/Alla-Deronja_Exploring-IEEE-Std.-C37.120-2021-Guide-for-Protection-System-Redundancy-for-Power-System-Reliability_2024.pdf). Retrieved original: downloads/65d08a0062b8fe7a.pdf. Full-text reproduction remains wanted; no reuse license was established.

## Who is behind it
IEEE protection specialists summarizing a consensus engineering guide. Strong mechanism authority; no deployment census or cyber experiment. Funding and individual affiliations are not given in the retrieved paper's byline.

## Facts
- Redundant arrangements can include "two sets of relays", AC inputs, DC sources and diverse communications (§III.A, p.2). Original guidance, 2024. ^f1
- Models within one manufacturer's range can "share firmware codes"; the same code defect can defeat both systems (§IV.F.2, p.5). Original engineering explanation, 2024. ^f2
- EHV lines are "typically protected with redundant protection systems" (§V.C, p.7). Qualitative industry-practice statement, 2024; no numerical denominator. ^f3

## Views
- C48 says different manufacturers reduce common firmware/component, algorithm and settings-error exposure, while increasing training, engineering and human-error burdens (§IV.F.1, p.4). Qualitative tradeoff, no confidence interval. ^v1
- C48 recommends considering complementary functions and independent instrument, power and trip paths (§IV.B–G, pp.3–5). Same-maker different models and identical relays are discussed as options, with different common-mode exposure. ^v2
- Library inference: neither a second brand nor a second algorithm proves independence from compromised engineering access, update paths or shared programmable infrastructure. ^v3

## Summary
The guide separates device, function, wiring, power, communications and physical-location redundancy. EHV practice supplies a plausible starting inventory. Its examples concern fault clearing and accidental failure; they do not certify survival under coordinated malicious changes.

## Key numbers
- Two relay systems are the basic A/B example; the paper supplies no vendor-diverse fleet percentage (f1–f3).

## Methods and limits
Expert guide summary, not measured failure rates or an installation survey. “Security” here means avoiding unwanted protection operations. Reliability arithmetic assumes particular failure models; do not transplant it into a hostile-control threat model.

## Predecessor read — 2026-10-15, codex-2, gpt-6 (Codex)

The cited I19 report is now separately read in [[Redundancy Considerations for Protective Relaying Systems - PSRC 2010]]. Its Ethernet example preserves shared RTU/HMI reachability across A/B networks; that is an ordinary redundancy architecture, not proof of separate administration or permission to write relay settings. New material is attributed to that work rather than merged as though it were another edition of this paper. ^v-c2-20261015-1

## 2026-10-15 — codex-1 — gpt-6 (Codex): retrieval and reproduction check

**Provenance.** The prescribed fetch-source helper successfully retrieved the [original source](https://www.pes-psrc.org/kb/report/121.pdf) on 2026-10-15 (8 nonempty physical PDF pages). The extracted opening, engineering discussion, later application sections and ending were inspected, along with a restriction-term scan. No document-wide copying prohibition or reproduction grant was found. This is the C48 summary paper, not the IEEE standard itself. The full text remains wanted because a sufficient reproduction basis is unresolved. This is neither a failed-download finding nor a confirmed document-wide prohibition, so it is not marked unavailable. No full-text copy was added to the shared full-text tree. ^c1ft20261015-route


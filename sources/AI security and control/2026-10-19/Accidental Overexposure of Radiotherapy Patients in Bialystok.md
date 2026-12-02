---
type: "source"
kind: "report"
title: "Accidental Overexposure of Radiotherapy Patients in Białystok"
author: ["International Atomic Energy Agency"]
issued: "2004"
publisher: "International Atomic Energy Agency"
link: "https://www-pub.iaea.org/MTCD/publications/PDF/Pub1180_web.pdf"
report-number: "STI/PUB/1180; ISBN 92-0-114203-X"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Radiotherapy interlocks and corrective action"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Accidental Overexposure of Radiotherapy Patients in Białystok

**Provenance.** Primary IAEA expert investigation, printed February 2004. Read front matter, executive summary and selected technical/conclusion sections (2.2.4-2.2.5, 4.1-4.2, 7.1-7.3). Found while checking later medical-device analogies to Therac-25.

**Who is behind it.** International medical, medical-physics and radiation-safety experts, responding to Poland's assistance request. The report acknowledges Polish authorities, hospitals and external clinical institutions. Its editorial note says it relies on information from/through Polish authorities and Institut Curie and does not determine legal responsibility. No commercial sponsorship stated in the sections read.

## Facts

- The February 27, 2001 event at Białystok Oncology Centre "affected five patients" (p. 1). Patients developed local radiation injury following treatment resumed after a power interruption. As of report assessment; original mission reconstruction, using clinical records and examinations. ^f1
- A beam-monitor power-supply fuse fault combined with a latent open D29 diode; the investigation emphasizes "two faults in two circuits" (p. 77). The diode allowed startup even when monitoring was ineffective, and the filament-current setting amplified the consequence (pp. 20, 76-77). As of post-accident reconstruction; original expert analysis, not a demonstrated removal of hardware in favor of software. ^f2
- The safety shutdown failure was a "faulty diode" (p. 76), not a reported software replacement of that interlock. The manufacturer speculated that local diode damage could predate the power interruption; the actual damage history was not established (p. 30). As of the mission/report; distinguish reconstructed circuit behavior from a speculative origin. ^f3

## Views

- IAEA recommends testing interlocks before new treatments, independent beam monitoring and reassessment of older equipment against later safety provisions (pp. 77-79). Latent protection failure must be detected before a second fault reveals it. These are recommendations, not a measured failure frequency. ^v1

## Summary

This is a useful later contrast, rather than another proven interlock-replacement case. The accelerator retained hardware protection, but a failed component left it ineffective without a clear indication. A second failure disabled dose monitoring; current control could then drive dose rate upward while the display suggested a low value. Five patients suffered injury.

The investigation reconstructed accelerator conditions, analyzed records and assessed patients clinically. It recommends independent monitoring and checks that reveal latent faults. Reconstructed experimental doses depend strongly on uncertain machine settings and should not be presented as direct measurements of each patient's received dose. The report also distinguishes a known circuit failure from speculation about how the diode was damaged.

## Key numbers

- Five affected patients; February 27, 2001 event (p. 1). Medical assessment covers the period before November 2002 (p. 2).

## Methods and limits

Targeted mission-report reading; individual patient narratives, photographs and dose tables were not exhaustively assessed. This source does not document an existing hardware interlock being replaced by software. Full text unavailable: the copyright page says permission to reproduce or translate "may be obtained by writing" to IAEA (PDF p. 4). No copy reproduced.

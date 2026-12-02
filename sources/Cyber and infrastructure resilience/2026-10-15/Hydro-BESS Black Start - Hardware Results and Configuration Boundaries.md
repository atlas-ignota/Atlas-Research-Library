---
type: source
kind: paper
title: "Demonstration of Power System Black Start with Hydropower Generator and Battery Energy Storage"
author: ["Yan, Weihang", "Gevorgian, Vahan", "Koralewicz, Przemyslaw", "Wallen, Robb", "Shafiul Alam, S M"]
issued: 2025-07-27
publisher: "2025 IEEE Power & Energy Society General Meeting (PESGM)"
link: "http://dx.doi.org/10.1109/PESGM52009.2025.11225808"
doi: "10.1109/pesgm52009.2025.11225808"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://doi.org/10.15223/policy-029"
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Hydro-BESS Black Start - Hardware Results and Configuration Boundaries.md"
---

# Demonstration of Power System Black Start with Hydropower Generator and Battery Energy Storage

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Read January 2026 institutional preprint NLR/CP-5D00-92082, not publisher edition; 2025 conference metadata. Printed-page citations.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://docs.nlr.gov/docs/fy26osti/92082.pdf). No full text: "Permission from IEEE must be obtained for all other uses" (PDF p.2, followed by redistribution-to-servers/lists restriction). Bibliography verified with the library bib helper using `10.1109/PESGM52009.2025.11225808`; identifier lookup and retraction flag succeeded.

## Who is behind it
NREL/INL power-systems researchers test their own apparatus; DOE water-power funding (p.1). Feasibility-demonstration incentives, not independent certification.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Physical 2-MW generator/1-MW BESS test bed: same-bus grid-following support raised frequency nadir 52.81→"56.14 Hz" (§§II,III-A, pp.2–3). Source as of 2025. ^f1
- Remote-bus 200-kW step: 1% droop "eventually trips" the BESS; 3% oscillations damped after approximately 10 seconds (§III-B, p.4). Source as of 2025. ^f2
- Grid-forming island synchronization produced a 59.93-Hz nadir; operators needed to "manually adjust" active-power reference before synchronization (§III-C, pp.4–5). Source as of 2025. ^f3

## Views
Authors advocate bottom-up restoration (§IV). Library inference: these results establish conditional hardware capability, not autonomous community restoration. ^v1

## Summary
The hardware demonstration varies storage position, control mode and tuning rather than treating storage capacity alone as restoration assurance. Some configurations improve the frequency nadir; another trips, while synchronization requires manual adjustment. Physical electrical hardware is combined with real-time turbine simulation. The results support configuration-dependent capability, without repeat-count or full-community restoration evidence.

## Key numbers and locations
- 2-MW generator/1-MW BESS; nadir 52.81→56.14 Hz; remote 200-kW step trips at 1% droop (§§II, III-A–B; f 1–f 2).

## Methods and limits
Generator, commercial BESS and 3-MVA load bank were physical; turbine/governor were RTDS-emulated, turbine "simulated in real time" (§II, p.2). Synchronized acquisition: 50 kHz. No repeat counts, confidence intervals or measurement-error bounds reported; a voltage artifact is attributed to frequency-shift measurement error (p.5). Secondary frequency control was absent.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015

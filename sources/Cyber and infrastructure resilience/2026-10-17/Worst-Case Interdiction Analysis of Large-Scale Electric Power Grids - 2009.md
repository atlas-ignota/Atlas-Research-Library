---
type: "source"
kind: "paper"
title: "Worst-Case Interdiction Analysis of Large-Scale Electric Power Grids"
author: ["Salmeron, Javier","Wood, Kevin","Baldick, Ross"]
issued: "2009-02"
publisher: "IEEE Transactions on Power Systems"
link: "https://doi.org/10.1109/TPWRS.2008.2004825"
doi: "10.1109/tpwrs.2008.2004825"
license: "NPS archive identifies this as a U.S. Government work without U.S. copyright protection; IEEE restrictions footer also appears"
tier: 1
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid interdiction models and physical-attack estimates"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Worst-Case Interdiction Analysis of Large-Scale Electric Power Grids

**Provenance.** Peer-reviewed follow-up to [[Analysis of Electric Grid Security Under Terrorist Threat - Salmeron 2004]], read in the NPS [archived edition](https://hdl.handle.net/10945/36728). DOI helper verified metadata. The archive cover explicitly declares a U.S. Government work; the article also retains its original IEEE licensed-download footer. Preserve that provenance rather than silently deleting either notice.

**Who is behind it.** NPS operations researchers Salmeron and Wood and UT Austin electrical engineer Baldick; supported by DOE, ONR and AFOSR (p.96). Their interest is identifying defensive investments through worst-case optimization. The real regional input data were supplied by a NERC reliability council; inferred substation boundaries and demonstration repair times constrain interpretation.

## Facts

- **Regional model and site definition.** The U.S. Regional Grid model has over 5,000 buses, 5,000 lines and 1,000 transformers, close to 70,000 MW load and over 90,000 MW generation. "These data omit substation information" (p.102, §III.C); the authors infer over 500 substations from transformer/bus connectivity. They are modeled groupings, not verified physical sites with measured geographical separation. Original model, as of 2009. ^f1
- **Five-substation long-term case.** The baseline energy-maximizing case "interdicts ﬁve substations" (p.102; Table III p.103). At resource budget M=15, it sheds 5,537/3,339/884 MW in peak/normal/valley periods throughout hours 0–360, for 1,095.0 GWh unserved energy. Table III visually checked. Original partial-regional-outage result, as of 2009, not a countrywide collapse. ^f2
- **Repair inputs are illustrative.** Regional repair durations are 48 hours for lines, 96 for transformers, 180 for buses and 360 for substations. The authors call them "generally optimistic" and used "only for demonstration" (p.102, §III.C). These are inputs, not fitted restoration observations. Original assumptions, as of 2009. ^f3
- **Same budget, different persistence.** Table II's peak-loss baseline initially sheds 8,395 MW but only 232.3 GWh overall; after 180 hours "disruption vanishes completely" even with a substation still offline (p.102). Table II visually checked. Original comparison, as of 2009. ^f4
- **Demand and dynamics.** A three-segment daily load-duration curve uses peak, 75%-of-peak and 45%-of-peak demand for 20%, 50% and 30% of the day (p.102). The objective evaluates operation "following the initial restoration" (p.97); initial cascades are outside this post-restoration DC OPF model (pp.96–97,100). Original assumptions, as of 2009. ^f5

## Views

- Salmeron, Wood and Baldick argue that medium-term and long-term objectives yield different component priorities (p.103). The algorithm's bounds rely on an assumption empirically supported in their tests but not universally valid mathematically (§II.B–C); no observed violations in their trials is not a general guarantee. ^v1

## Summary

This paper extends the earlier benchmark work to a large regional grid and a more efficient decomposition algorithm. Multiple DC optimal-power-flow problems represent demand periods and successive repair states. The operator can redispatch surviving generation and shed load after damaged and undamaged components have been distinguished.

Its most relevant result is the five-modeled-substation baseline: partial loss of service through the assumed 15-day repair window, totaling 1,095 GWh (Table III). Optimizing only the initial peak gives 8,395 MW lost at first but 232.3 GWh cumulative loss and no load shedding after hour 180 (Table II). That comparison directly illustrates the difference between outage initiation and persistence.

The five are inferred transformer/bus groups because the reliability-council dataset lacked substation boundaries. The source does not verify that these are five separately located physical sites, nor that the regional result transfers to a national interconnection or a contemporary grid. Its 48–360-hour regional repair inputs are explicitly demonstrations. The RTS benchmark section separately uses the older 72/360/768-hour schedule (§III.B); those two schedules must not be merged.

## Key numbers

- Five inferred substations, M=15, 1,095.0 GWh through hour 360: Table III, p.103; Facts f2.
- 8,395 MW initial and 232.3 GWh total in peak-loss baseline: Table II, p.103; Facts f4.
- Regional repair inputs 48/96/180/360 hours: p.102; Facts f3.

## Methods and limits

Table II contains an unresolved arithmetic inconsistency: its 48–180-hour peak row lists 1,826 MW, 26.4 segment-hours and 43.8 GWh. Multiplying the printed MW and hours gives about 48.2 GWh. This note reports the published 232.3-GWh total as printed, rather than silently recalculating a replacement total. Table III's separate 1,095.0-GWh result does not depend on that row.

Bilevel interdiction and global Benders decomposition with DC OPF and fixed component repair durations. The long-term baseline reaches a 1% optimality gap under its stated assumption; the peak baseline terminates with a 10.9% gap (Table II footnote). This is a worst-case scenario calculation, not a probability estimate or a demonstrated restoration exercise. No explicit geographical-distance constraint is reported.

---
type: "source"
kind: "paper"
title: "A Virtual Synchronous Generator Approach to Resolving Microgrid and Battery Protection Challenges"
author: ["Glassmire, John","Cherevatskiy, Stanislav","Antonova, Galina","Fretwell, Anthony"]
issued: "2020"
publisher: "Western Protective Relay Conference"
link: "https://wprcarchives.org/wp-content/uploads/2024/04/glassmire_john_A-Virtual-Synchronous-Generator-Approach-to-Resolving-Microgrid-and-Battery-Protection-Challenges_2020.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A Virtual Synchronous Generator Approach to Resolving Microgrid and Battery Protection Challenges

## Provenance
Read WPRC's 15-page primary paper, located via Dalrymple trial searches; rendered p.12 to check power axes and timing. No DOI displayed. Full-text reproduction awaits a reusable edition.

## Who is behind it
Three Hitachi ABB authors and one ElectraNet author assess their own equipment/network.

## Facts
Original evidence, as reported in 2020:
- Black-start waveforms show six 6 MVA coupling transformers and one 25 MVA transformer soft-energised over "one second", followed by two 33 kV feeders (p.12). ^f1
- Figure 10's orange "Active Power Total Average" trace reaches roughly 0.9 MW then approximately 3 MW after settling; pickups approximately one minute apart. Visual estimates, not tabulated results or total outage-to-load time (p.12). ^f2
- Remote island detection uses a "redundant communications ring" over SDH, central equipment and four remote substations (pp.9–10). ^f3
- Controller logic and battery-management settings changed with supplier collaboration (p.11); VSG behaviour is tunable through "software adjustments" (p.1). ^f4

## Views
Authors advocate bottom-up restoration alongside conventional top-down methods (pp.12–13). ^v1

## Summary
Measured feeder energisation is distinct from the protection simulations on p.4 and continuity-of-supply history on p.14.

## Key numbers
Transformer ratings and observed feeder load are separate; local 8 MW peak demand (p.2) is not load restored in Figure 10.

## Methods and limits
No full restoration clock, firmware-integrity test or loss-of-SDH demonstration. On-site diesel appears in [[ESCRI-SA Operational Report 4 - Remote reboot and real islanding]].

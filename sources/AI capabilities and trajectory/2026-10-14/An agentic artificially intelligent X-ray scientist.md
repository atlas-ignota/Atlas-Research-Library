---
type: source
kind: paper
title: "An agentic artificially intelligent X-ray scientist"
author: ["Chen, Zhantao","Petsch, Alexander N.","Israelski, Aidan J.","Plumley, Rajan","Shen, Lingjia","Wang, Cong","Peng, Cheng","Ni, Yuan","Bansil, Arun","Chowdhury, Sugata","Li, Mingda","Thayer, Jana B.","Thampy, Vivek","Turner, Joshua J."]
issued: 2026-07-01
publisher: "Nature Machine Intelligence"
link: "http://dx.doi.org/10.1038/s42256-026-01261-5"
doi: "10.1038/s42256-026-01261-5"
accessed: 2026-10-14
license: "https://creativecommons.org/licenses/by-nc-nd/4.0"
tier: 2
areas: ["AI capabilities and trajectory","Robotics and autonomous weapons"]
topics: ["AI-operated laboratories and scientific infrastructure"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# An agentic artificially intelligent X-ray scientist

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text, supplementary notes and selected reviewer reports; conversation logs and code not audited.

## Who is behind it

Facility-led SSRL/SLAC instrument demonstration, primarily US DOE supported. Authors evaluate their own workflow and received rapid-access beamtime.

Draft’s assessment: Peer-reviewed facility-led proof of concept. Experiments strengthen feasibility evidence; beamtime, developer-designed guidance and repeats constrain reliability claims.

## Facts

- Real commands were “relayed by a human experimentalist” without modification. Results, real deployment. The model planned actions; execution retained a safety intermediary. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Real configurations were “not systematically repeated under identical conditions”. Same section. Simulation used ten runs per model, not physical validation. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Authors used “Claude Opus 4” physically, versus Sonnet 4 and Gemini 2.5 Flash benchmarks. Same section. Simulation-to-real comparisons also change model. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Guidance was “primarily developed with Claude models”. Supplementary Note 4. Benchmarks are not neutral model rankings. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors frame this as integration of existing reasoning models, not a new learning algorithm. Moderate weight for supervised instrument operation; low for quantified acceleration or unrestricted autonomy. ^v1

Analyst: prompt refinement and short-term correction reuse are not weight learning. Broad alignment-error thresholds differ from crystallographic precision. Compare against expert and deterministic baselines, accounting for preparation effort, failures, relay time and physical safeguards. ^v2

## Summary

The study integrates existing reasoning models, structured tools and a virtual beamline to perform crystal-sample alignment. Agents select reflections, configure scans, interpret detector images and iterate toward an orientation matrix. The physical demonstration deploys Claude Opus 4 at SSRL after development in simulation. The agent plans commands, while a human relays them to satisfy facility safety requirements. This supports feasibility of supervised reasoning and instrument orchestration under experimental imperfections. It does not supply a physical success-rate estimate: valuable beamtime prevented identical repeated configurations. Guidance and simulator preparation are part of the demonstrated system rather than evidence that an unprepared model can operate arbitrary facilities.

## Key numbers

- Real deployment: Claude Opus 4; observed η offset about 1.22 degrees.

## Methods and limits

- Real configurations unrepeated; simulator and prompt preparation constrain generalization.

## Source check — 2026-10-14

- f1: verified (Results, Deploying the AI X-ray scientist on a real synchrotron experiment). Commands passed through a fixed human safety relay; separate main text says they were executed without modification. [Primary passage](https://www.nature.com/articles/s42256-026-01261-5).
- f2: verified (Same Results subsection). The limitation concerns real beamline configurations, despite repeated virtual benchmarking. [Primary passage](https://www.nature.com/articles/s42256-026-01261-5).

- No fact repair. Reviewer checked main Results and funding, not supplementary Note 4; retain that original draft provenance separately.

## Versions and access routes

- [Source edition / access route](https://www.nature.com/articles/s42256-026-01261-5).

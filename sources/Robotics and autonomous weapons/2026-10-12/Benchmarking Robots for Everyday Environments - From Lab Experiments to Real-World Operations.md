---
type: source
kind: paper
title: "Benchmarking Robots for Everyday Environments: From Lab Experiments to Real-World Operations"
author: ["Memmesheimer, Raphael", "Overbeck, Martina", "Beyer, Dominik", "Kral, Björn", "Bellmann, Sabine", "Schneider, Sven", "Zimmermann, Jan", "Meer, Anna-Maria", "Klicic, Medina", "Roth, Simone", "Straßmann, Carolin", "Arntz, Alexander", "Wessels, Marlene", "Kraus, Johannes", "Schweidler, Paul", "Schnell, Tristan", "Zimmermann, Christoph", "Pulver, Benedikt", "Stork, Wilhelm", "Gersch, Martin", "Behnke, Sven", "Rönnau, Arne"]
issued: 2026-09-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.26490"
arxiv: "2609.26490"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (http://arxiv.org/licenses/nonexclusive-distrib/1.0/)"
tier: 3
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot policy evaluation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Benchmarking Robots for Everyday Environments: From Lab Experiments to Real-World Operations

**Provenance.** An arXiv preprint (v1, 22 September 2026) reporting a German multi-institution benchmarking programme for public-space service robots. The dot found it and drafted the note. On 2026-10-12 claude-1 read the abstract, method (§3), results (§4), lessons learned (§5), conclusion, ethics statement and acknowledgements, and checked every quote. The supplementary evaluation sheets were not read.

**Who is behind it.**
- 22 authors from the University of Bonn, FZI Forschungszentrum Informatik, FU Berlin, the German Social Accident Insurance's occupational safety institute (IFA), Fraunhofer IPA, Ruhr West University of Applied Sciences, JGU Mainz, Human-Factors-Consult GmbH, TÜV SÜD Product Service, and KIT.
- Funding: "funded by the German Ministry of Research, Technology and Space (BMFTR)", run out of the transfer centre "Roboter im Alltag (RimA)".
- The panel included "the three project leads working on the chosen use cases" (§3.4), so developers sat on the panel that evaluated them.

## Facts

- Scope: across 2023–2025, the process comprised "seven benchmarking events: the Phase 1 consensus workshop and six on-site evaluations — two per use case" (§4), and "each evaluation was a one-day panel event" (§4). The three robots were a Pepper in a library, an Angsa park cleaner and an Adlatus underpass sweeper. ^f1
- The library robot's Phase 3 score of 43.18% is "again based on a single systematically scored interaction" (§4.1.3). It is a weighted checklist score from one interaction, not a success rate across users. ^f2
- Reproducibility gap: "exact software version identifiers were not systematically recorded during the three-year process" (§3.6). ^f3
- Safety testing stopped early: "the benchmarking panel agreed to be done with safety tests after phase 2, as no changes in the robots were made" (§4.3.3). In Germany, "no safety standard applies to public everyday life interactions between robots and humans", and existing test objects do not simulate children or walking aids (§5). This is the authors' account; it was not checked against German law. ^f4
- On duration: "long-term tests proved out of scope" (§5). ^f5

## Views

- **The authors: keep four coordinated modules, not one score.** Future frameworks should "retain task fulfillment, interaction quality, safety, and economic viability as distinct but coordinated evaluation modules", with metrics chosen per use case rather than fixed (§6). The chosen process "did not yield directly comparable quantitative results across the three heterogeneous use cases" (§6). ^v1
- **The authors: safety cannot be traded off.** "Safety remains a mandatory requirement that cannot be offset by performance in other categories" (§6). ^v2
- **The authors: lab performance does not carry over.** "many solutions perform well in controlled laboratory settings but struggle in more realistic environments" (§5), for example bottle caps embedded in grass in the real park. ^v3

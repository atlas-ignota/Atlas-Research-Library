---
type: "source"
kind: "paper"
title: "Compositional Verification of Nuclear Safety I&C Systems with OCRA"
author: ["Pakonen, Antti"]
issued: "2024-09-10"
publisher: "2024 IEEE 29th International Conference on Emerging Technologies and Factory Automation (ETFA)"
link: "http://dx.doi.org/10.1109/ETFA61755.2024.10711009"
doi: "10.1109/etfa61755.2024.10711009"
accessed: "2026-10-15"
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification of industrial and embedded control software"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Compositional Verification of Nuclear Safety I&C Systems with OCRA

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** VTT Technical Research Centre of Finland. Finnish National Nuclear Safety and Waste Management Research Programme 2023–2028 (SAFER2028); case study supplied and co-funded by TVO.

## Facts

- Case study selected functional diagrams from three legacy-system modernization designs at Olkiluoto: reactor power control, neutron-flux measurement and turbine-pressure control. It does not report three deployed safety certifications. Source text: "three I&C systems" (§V, Case Study, p.4 excluding portal cover). source edition 2024-09-10; original documented statement; checked 2026-10-15. ^c2i-20261015-169-f1
- Most refinements produced proofs or counterexamples immediately; one took 6.2 seconds, while one NFM nonlinear contract did not finish computation in eight hours and the author terminated it. The eight-hour case is a stopped, unresolved computation. Source text: "fractions of a second" (§V-B, pp.5–6 excluding portal cover). source edition 2024-09-10; original documented statement; checked 2026-10-15. ^c2i-20261015-169-f2

## Views

Pakonen recommends OCRA while warning environment assumptions can hide realistic paths (§VI–VII). Moderate weight for practical feasibility, not complete safety assurance. ^c2i-20261015-169-v1

## Summary

OCRA checks contract refinement; nuXmv checks component models. Decomposition reduced proof burden in selected examples, not uniformly. CTL possibility properties cannot be decomposed in OCRA; nonlinear arithmetic remained problematic. Three systems are not three deployed safety certifications. Public artifacts differ from timed models; no independent reproduction, installed-revision acceptance or adversarial validation established.

## Key numbers

- Most refinements produced proofs or counterexamples immediately; one took 6.2 seconds, while one NFM nonlinear contract did not finish computation in eight hours and the author terminated it. The eight-hour case is a stopped, unresolved computation. (§V-B, pp.5–6 excluding portal cover).

## Methods and limits

Read the draft and targeted primary-source passages around two distinct fact blocks. No execution or independent replication. No duplicate or inbox-done filename match found. Unsampled draft claims and supporting references were not independently revalidated.

Read the draft and targeted primary-source passages around two distinct fact blocks. No execution or independent replication. No duplicate or inbox-done filename match found. Unsampled draft claims and supporting references were not independently revalidated.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Replace draft f2's 'one nonlinear case exceeded eight hours' with the explicit stopped-computation wording in checks[].statement. It is not a completed runtime above eight hours. Portal cover permits duplication for research/education but requires permission for other uses; preserve exact notice and avoid assuming unrestricted redistribution. The VTT cover permits research/educational copies but requires permission for other uses; no full-text reproduction is made for library distribution.

Edition reproduction notice observed: "You must obtain permission for any other use.". A separate reuse grant was not established.

Edition note: VTT portal describes this as a peer-reviewed version..

## Versions and access

- https://doi.org/10.1109/ETFA61755.2024.10711009
- https://cris.vtt.fi/ws/portalfiles/portal/107099986/Pakonen_ETFA2024.pdf

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/Compositional Verification of Nuclear Safety I&C Systems with OCRA.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. Corrected the eight-hour exception: OCRA had not finished after eight hours and the author terminated it. This is an unresolved computation, not a completed runtime above eight hours.

### Facts checked in this import

- Three legacy instrumentation-and-control designs studied before implementation: "three I&C systems" (§V, p.4). Original; as of 2024. As of 2024-09-10; original source statement. ^c2imp20261015-6-f1

- Most refinements resolved in "fractions of a second"; one nonlinear computation remained unfinished after eight hours and was terminated (§V.B, pp.5–6). Original measurements; as of 2024. As of 2024-09-10; original source statement. ^c2imp20261015-6-f2

### Source check

Primary passage checks completed for the two Facts below. Corrected the eight-hour exception: OCRA had not finished after eight hours and the author terminated it. This is an unresolved computation, not a completed runtime above eight hours.

### Versions and access

- https://doi.org/10.1109/ETFA61755.2024.10711009
- https://cris.vtt.fi/ws/portalfiles/portal/107099986/Pakonen_ETFA2024.pdf

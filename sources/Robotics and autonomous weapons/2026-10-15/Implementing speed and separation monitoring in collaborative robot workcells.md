---
type: "source"
kind: "paper"
title: "Implementing speed and separation monitoring in collaborative robot workcells"
author: ["Marvel, Jeremy A.","Norcross, Rick"]
issued: "2017-04"
publisher: "Robotics and Computer-Integrated Manufacturing"
link: "http://dx.doi.org/10.1016/j.rcim.2016.08.001"
doi: "10.1016/j.rcim.2016.08.001"
accessed: 2026-10-15
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Implementing speed and separation monitoring in collaborative robot workcells

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** U.S. National Institute of Standards and Technology

## Facts

- NIST rail-mounted six-DOF robot manipulator reaction time evaluated by repeated trials at 0.113s, plus0.019s at0.999 confidence; distinct from braking duration and periodically reassessed. Source text: "0.113 s" (§5, Reaction times (version of record); §V (PMC author manuscript)). source edition 2017-04; original documented statement; checked 2026-10-15. ^c2i-20261015-161-f1
- Custom testbed had about220ms between physical position and reporting that same position, demonstrating stale coordinates. Source text: "220 ms" (§8.1, Technology requirements (version of record); §VIII.A (PMC author manuscript)). source edition 2017-04; original documented statement; checked 2026-10-15. ^c2i-20261015-161-f2

## Views

Authors favor application-specific validation of sensing, braking and protective distance, rather than assuming an equation guarantees safety. Strong metrological guidance; examples do not certify other robots. ^c2i-20261015-161-v1

## Summary

Track the whole kinematic chain and held objects: a stationary tool-center does not mean every link is stationary. Braking varies with pose, payload, trajectory and wear; reaction delay and braking duration are separate quantities.

Safety-relevant error includes perception, timestamps, communication and physical response. Sensor ratings alone do not establish integrated-system reliability. Verification needs independent ground truth, repetitions and worst-case scrutiny.

Their proposed refinements and statements about missing standards describe 2016; requirements need separate checking.

## Key numbers

- NIST rail-mounted six-DOF robot manipulator reaction time evaluated by repeated trials at 0.113s, plus0.019s at0.999 confidence; distinct from braking duration and periodically reassessed. (§5, Reaction times (version of record); §V (PMC author manuscript)).
- Custom testbed had about220ms between physical position and reporting that same position, demonstrating stale coordinates. (§8.1, Technology requirements (version of record); §VIII.A (PMC author manuscript)).

## Methods and limits

Dot reading record: Read manuscript text/tables; figures and cited standards uninspected. NIST metrology researchers involved in standardization. Peer-reviewed analysis with laboratory examples; historical standards landscape, not current compliance advice.

Read draft and targeted primary-source passages around two quoted facts; no code execution, figure inspection or independent replication. Searched all sources and vault 10 sources by title, canonical URL and identifiers; no duplicate found. No matching inbox-done filename found.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Primary PMC fetch returned reCAPTCHA rather than paper text; Europe PMC fullTextXML returned HTTP500. Official NIST version-of-record PDF supplied readable primary text. Version of record uses Arabic sections 5 and8.1; draft uses Roman sections from PMC manuscript. Keep edition-specific section labels clear. The paper's §8.2 explicitly calls for independently and safely verifying the observer system; also spot-checked, but not counted as one of two sampled facts.

Edition reproduction notice observed: "Published by Elsevier Ltd.". A separate reuse grant was not established.

The dot draft reported this broader reading scope: Read manuscript text/tables; figures and cited standards uninspected. NIST metrology researchers involved in standardization. Peer-reviewed analysis with laboratory examples; historical standards landscape, not current compliance advice.

## Versions and access

- https://doi.org/10.1016/j.rcim.2016.08.001
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5117641/
- https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=914783
- https://www.ebi.ac.uk/europepmc/webservices/rest/PMC5117641/fullTextXML
- https://www.nist.gov/publications/implementing-speed-and-separation-monitoring-collaborative-robot-workcells
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5117641/ (web rendered manuscript succeeded)

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot 2026-10-15/Speed and Separation Monitoring - Validate the Entire Sensing-to-Stopping Chain.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- “0.113 s” was one rail-mounted robot’s evaluated reaction time, with +0.019 seconds at 0.999 confidence (§V); not a universal bound or stopping time. As of 2017-04; original source statement. ^c2imp20261015-114-f1

- A testbed reported position about “220 ms” late (§VIII.A), illustrating that accurate coordinates can still be stale. As of 2017-04; original source statement. ^c2imp20261015-114-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://doi.org/10.1016/j.rcim.2016.08.001
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5117641/
- https://www.ncbi.nlm.nih.gov/research/bionlp/RESTful/pmcoa.cgi/BioC_xml/PMC5117641/unicode

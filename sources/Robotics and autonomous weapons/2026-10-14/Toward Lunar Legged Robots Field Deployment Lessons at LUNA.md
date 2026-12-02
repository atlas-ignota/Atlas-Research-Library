---
type: source
kind: paper
title: "Toward Lunar Legged Robots: Field Deployment Lessons at LUNA"
author: ["Fuhrer, Adrian","Church, Joseph","Fischer, Oliver","Talbot, William","Faesch, Nicolas","Hofmann, Yannic","Kolvenbach, Hendrik","Tanaka, Yusuke","Hutter, Marco"]
issued: "2026-10-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.12276"
arxiv: "2610.12276"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot evaluation inputs, supervision and resource accounting"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward Lunar Legged Robots: Field Deployment Lessons at LUNA

**Provenance.** ETH Zurich field-campaign preprint, exact arXiv v1 HTML; reports 2025 ESA/DLR LUNA analogue tests. Reading scope: Read abstract/introduction, deployment setup, crater/mission findings, dust/environment and communication limits, readiness discussion and funding; figures/data uninspected.

**Who is behind it.** ETH Zurich Robotics Systems Lab authors evaluate their robots and test campaign. LunarLeaper acknowledges CHiwi Foundation, SERI NASO, Moog, maxon and MARVIS funding.

## Facts

- During crater traverses "the robot was teleoperated" and commands adjusted to escape loose regolith (§IV-A). (§IV-A; as of 2025; original source). ^f1
- ANYmal-D completed "11 missions", traversing 20–100 m within the 19×17 m field (§IV-C;Table I). (§IV-C;Table I; as of 2025; original source). ^f2

## Views

- Fuhrer and colleagues recommend granular-contact locomotion, dust-aware control, illumination-robust perception and complementary mission-level validation; they place current systems near TRL 4–5. ^v1

## Summary

This campaign reports physical deployment lessons from quadrupeds walking through loose lunar-regolith simulant and crater terrain. Successful traverses coexist with traction failures, intervention, dust exposure and visual-localization degradation. Terrain preparation and unreliable wireless links complicate repeatability and operation. Gravity offloading and protective coverings introduce additional artifacts. The work is useful for identifying missing engineering dependencies in autonomy forecasts, but it does not establish a mission reliability rate or flight readiness. The authors recommend combining improved contact modeling with dust, thermal, perception and operational validation.

Fuhrer and colleagues recommend granular-contact locomotion, dust-aware control, illumination-robust perception and complementary mission-level validation; they place current systems near TRL 4–5.

Library assessment based on the imported draft and sampled checks: Magnecko used simulated rigid-contact RL plus tethered gravity offloading; ANYmal used stock locomotion under Earth gravity. Tether artifacts, atmosphere and uncharged simulant limit lunar transfer.

Qualitatively, terrain preparation affected foot comparisons more than geometry; aggressive feet produced visible dust, while protective coverings risked heat dissipation. Dust and illumination degraded perception, and unreliable WiFi required wired links for some tests.

No failure-rate, endurance or comparative-foot benefit estimate is established. Dataset collection and successful traverses do not establish mission autonomy. Library note: physical capability forecasts must include maintenance, sensing, communications and operating support alongside locomotion.

Qualitative 2025 analogue campaign with Magnecko and ANYmal-D. Earth atmosphere/gravity, uncharged simulant, tether offloading artifacts and manually prepared terrain limit lunar transfer. Figures, datasets and comparative failure rates not independently inspected.

## Key numbers

- 11 missions, 20–100 m traverses, 19×17 m field (§IV-C).

## Methods and limits

Qualitative 2025 analogue campaign with Magnecko and ANYmal-D. Earth atmosphere/gravity, uncharged simulant, tether offloading artifacts and manually prepared terrain limit lunar transfer. Figures, datasets and comparative failure rates not independently inspected.

## Source check

Two quoted draft facts were checked against the primary text. Traversal success includes teleoperation and command adjustment; not mission autonomy. No quantified reliability or comparative-foot superiority established.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.12276v1)

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Authors report own LUNA robot campaign; acknowledgments list CHiwi Foundation, SERI NASO, Moog, maxon and MARVIS.

### Facts

- Crater traversal required intervention: the robot was teleoperated , with adjusted commands to escape loose simulant. Source text: "the robot was teleoperated" (§IV-A). source edition 2026-10-08; original documented statement; checked 2026-10-15. ^c2i-20261015-076-f1
- ANYmal-D: 11 missions , with 20–100 m traverses in a 19-by-17 m test area. Source text: "11 missions" (§IV-C). source edition 2026-10-08; original documented statement; checked 2026-10-15. ^c2i-20261015-076-f2

### Views

Authors recommend integrating granular-contact modeling, dust-aware locomotion, illumination-robust perception and mission validation. Physical failure observations; limited evidence for quantified reliability or lunar autonomy. ^c2i-20261015-076-v1

### Summary

Magnecko used simulated rigid-contact RL plus tethered gravity offloading; ANYmal used stock locomotion under Earth gravity. Tether artifacts, atmosphere and uncharged simulant limit lunar transfer.

Qualitatively, terrain preparation affected foot comparisons more than geometry; aggressive feet produced visible dust, while protective coverings risked heat dissipation. Dust and illumination degraded perception, and unreliable WiFi required wired links for some tests.

No failure-rate, endurance or comparative-foot benefit estimate is established. Dataset collection and successful traverses do not establish mission autonomy. Library note: physical capability forecasts must include maintenance, sensing, communications and operating support alongside locomotion.

### Key numbers

- ANYmal-D: 11 missions , with 20–100 m traverses in a 19-by-17 m test area. (§IV-C).

### Methods and limits

Dot reading record: Read main text and Table I; figures/data uninspected. ETH Zurich report of its 2025 ESA/DLR campaign; iSparo 2026 listing. LunarLeaper acknowledges philanthropic, government and industrial funding.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main text and Table I; figures/data uninspected. ETH Zurich report of its 2025 ESA/DLR campaign; iSparo 2026 listing. LunarLeaper acknowledges philanthropic, government and industrial funding.

Bibliography helper did not complete successfully for this identifier; page/draft fields remain provisional. Retraction status was not independently established when the helper could not supply it.

### Versions and access

- https://arxiv.org/html/2610.12276v1

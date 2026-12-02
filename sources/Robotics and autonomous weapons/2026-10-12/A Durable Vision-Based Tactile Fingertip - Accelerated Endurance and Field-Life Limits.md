---
type: source
kind: paper
title: "A Durable Vision-Based Tactile Fingertip for Robotic Manipulation"
author: ["Cottrell, F. Richard", "Tippur, Megha H.", "Adelson, Edward H."]
issued: 2026-08-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.24242"
accessed: "2026-10-12"
tier: 1
arxiv: "2608.24242"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hand and tactile-sensor evaluation","Robot hardware endurance and serviceability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"

imported-from: "dot 2026-10-12/A Durable Vision-Based Tactile Fingertip - Accelerated Endurance and Field-Life Limits.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# A Durable Vision-Based Tactile Fingertip for Robotic Manipulation

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract, introduction, hardware description, repetitive-probe results and discussion passages; not fabrication audit.

**Who is behind it.** MIT CSAIL authors evaluate their own sensor.

## Facts

- The sensor has a replaceable cartridge. "replaceable sensing cartridge" (Abstract). As of 2026-08-25. This source is original for its own study, framework, or program description. [Source](https://arxiv.org/html/2608.24242v1). ^f1
- All nine tested sensors remained usable at test endpoints. "All nine sensors therefore remained functionally usable" (Section 6.2). As of 2026-08-25. This source is original for its own study, framework, or program description. [Source](https://arxiv.org/html/2608.24242v1). ^f2

## Views

- The authors propose durable, replaceable contact surfaces as a route to maintainable tactile sensing; no quantified confidence. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2608.24242v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This developer-authored preprint addresses a practical obstacle to robot manipulation: tactile contact surfaces wear even when cameras and electronics remain usable. The checked architecture and test passages describe a silicone fingertip protected by a thin polyurethane film and housed in a removable cartridge. Abrasion and repeated concentrated probing evaluate that surface under deliberately severe laboratory loading. Nine developed specimens still supplied usable tactile images when testing ended. Their recorded durations are therefore lower bounds on survival, rather than observed failure times or a fleet lifetime estimate.

The supplied draft additionally reports five-to-eight-day probing durations, small delamination blisters in three specimens, and substantially longer abrasion survival than the commercial specimens tested. It cautions that the abrasion endpoint was first visible protective-film rupture, not complete tactile failure. Small comparator samples and differing geometry, materials and intended use limit how confidently those results transfer to industrial tasks.

The important maintenance implication is separability: a worn contact component can be replaced without replacing the entire sensing system. That motivates tracking replacement labor and spare cartridges alongside sensor purchase cost. Preserved image interpretability does not establish unchanged force-estimation accuracy or manipulation success. The inspected sections support a promising durability and maintenance design, while the draft's broader industrial interpretation remains conditional on task-specific testing, environmental exposures and consistent failure definitions.

## Key numbers

- Nine sensors; seven stopped at five days, one at six, one at eight (Abstract; §6.2).

## Methods and limits

- Accelerated comparative tests; small samples and censored failure times.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

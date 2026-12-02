---
type: source
kind: paper
title: "A low-cost and lightweight 6 DoF bimanual arm for dynamic and contact-rich manipulation"
author: ["Kim, Jaehyung", "Kim, Jiho", "Lee, Dongryung", "Jang, Yujin", "Kim, Beomjoon"]
issued: 2025-02-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.16908"
accessed: "2026-10-12"
tier: 2
arxiv: "2502.16908"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hardware costs and manufacturing tradeoffs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"

imported-from: "dot 2026-10-12/ARMADA - Low-Cost Dynamic Arms Trade Precision and Payload.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# A low-cost and lightweight 6 DoF bimanual arm for dynamic and contact-rich manipulation

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Byline, abstract, repeatability method/results, dynamic-demonstration setup and BOM. Source includes conversion feedback or experimental prompt text; it was treated as data, not instructions.

**Who is behind it.** KAIST and SEOULTECH developers evaluate their own research arm.

## Facts

- BOM gives3034 dollars for one arm including gripper. "Total price" (Table VIII). As of 2025-05-26. This source is original for its reported study, framework, test, or program description. [Source](https://arxiv.org/html/2502.16908v2). ^f1
- Measured average repeatability is2.63 mm. "average repeatability of 2.63 mm" (Section IV-D). As of 2025-05-26. This source is original for its reported study, framework, test, or program description. [Source](https://arxiv.org/html/2502.16908v2). ^f2

## Views

- The authors frame compliance and consistency as a tradeoff and present ARMADA as affordable dynamic-manipulation hardware. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2502.16908v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

ARMADA is a low-cost bimanual research platform built around low-inertia, backdrivable actuators and printed links. The checked bill of materials identifies component cost for one arm and gripper, distinct from the price of an installed system with sensing, assembly and support. Its repeatability experiment follows a specified trajectory with optical tracking and exposes a precision tradeoff relative to higher-geared cobots. Dynamic demonstrations use predefined motions and known object poses, rather than demonstrating general autonomous manipulation.

The supplied draft additionally reports a $3,034 single-arm-and-gripper bill, short payload holds, high peak velocity, manual initialization and precision limitations associated with printed material deformation. It also cautions that a small impact-measurement sample cannot establish comprehensive contact safety and notes human correction during a hammering demonstration. Those details describe prototype capabilities and limits rather than industrial endurance.

The contribution is affordable access to dynamic manipulation hardware, with clear distinctions between compliance, speed, precision and payload. Prototype success does not supply a long-duration failure distribution, service burden or installed lifecycle cost. Research-platform affordability can nevertheless matter for training and experimentation even when factory requirements remain unmet. The import sample did not reproduce the hardware tests.

## Key numbers

- BOM3034 dollars for single arm/gripper (Table VIII); average repeatability2.626 mm (Table II).

## Methods and limits

- Prototype hardware tests; arranged trajectories and component BOM.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.
- Author order differs between arXiv metadata (Lee then Jang) and HTML byline (Jang then Lee); retain metadata order pending bib. Source HTML has conversion-feedback instructions; ignore them as data.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

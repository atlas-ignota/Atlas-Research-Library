---
type: source
kind: paper
title: "MIDAS Hand: Modular low-Impedance Direct-drive Anthropomorphic Sensing Hand"
author: ["Zhu, Alvin", "Zhu, Mingzhang", "Kim, Beom Jun", "Wang, Quanyou", "Ramos, Jose Victor S. H.", "Hong, Dennis"]
issued: 2026-07-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.14487"
accessed: "2026-10-12"
tier: 1
arxiv: "2607.14487"
doi: "10.48550/arXiv.2607.14487"
license: "CC BY 4.0"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hardware costs and manufacturing tradeoffs","Robot hand and tactile-sensor evaluation","Robot hardware endurance and serviceability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/MIDAS Hand - Low-Cost Hardware and the Endurance Evidence Boundary.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# MIDAS Hand: Modular low-Impedance Direct-drive Anthropomorphic Sensing Hand

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract, system-design and IV-D reliability passages; not complete paper audit.

**Who is behind it.** UCLA-associated developers evaluate their prototype and chosen comparisons.

## Facts

- Hand has 16 total and 13 active degrees of freedom, mass 700 g, and parts budget under $3,000. "bill of materials under 3,000 USD" (Abstract; III). As of 2026-07-16. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2607.14487v1). ^f1
- A two-hour repeated grasping test comprises 5,143 cycles and temperature converges near 49°C. "continuous 2-hour grasping test comprising 5,143 grasp cycles" (IV-D). As of 2026-07-16. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2607.14487v1). ^f2

## Views

- Authors argue integrated sensing and accessible modular hardware support manipulation research. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2607.14487v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

The prototype has four fingers, 16 total degrees of freedom but 13 active ones, weighs 700 g and reports a bill of materials under 3,000 USD. Abstract and III. Materials cost does not establish delivered product price, labor cost or industrial qualification. The endurance experiment is a continuous 2-hour grasping test comprising 5,143 grasp cycles. Temperature stabilized near 49°C; endpoint errors remained bounded under that repetitive test. It is not multi-shift field reliability or a lifetime distribution. The finger lifted 1.2 kg, but overheated shortly after lifting this load. A separate whole-hand grasp lifted about 9.5 kg. IV-A states: Actuators are torque-disabled. The authors argue accessible, modular, instrumented hardware can reduce the cost of manipulation research and data collection. The prototype is evidence against treating expensive commercial hand prices as universal hardware floors. It provides weaker evidence about reliable industrial substitutes because durability, thermal duty cycle, autonomous policies and manufacturing yield remain incompletely characterized. Neither peak demonstration establishes a continuous payload rating across grasps. Passive backdrive torque was approximately 0.02 Nm in the described protocol.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- 16 total/13 active DoF; 700 g; <$3,000 (Abstract).
- 2 h; 5,143 cycles; ~49°C (IV-D).

## Methods and limits

- Own-prototype characterization; repetitive short-duration test rather than field failure distribution.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts confirmed against primary passages read this session.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

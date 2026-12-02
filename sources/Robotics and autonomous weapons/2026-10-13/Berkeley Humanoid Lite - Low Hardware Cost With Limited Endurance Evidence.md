---
type: "source"
kind: "paper"
title: "Demonstrating Berkeley Humanoid Lite: An Open-source, Accessible, and Customizable 3D-printed Humanoid Robot"
author: ["Chi, Yufeng","Liao, Qiayuan","Long, Junfeng","Huang, Xiaoyu","Shao, Sophia","Nikolic, Borivoje","Li, Zhongyu","Sreenath, Koushil"]
issued: "2025-04-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.17249"
arxiv: "2504.17249"
accessed: "2026-10-13"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot hardware costs and manufacturing tradeoffs","Robot hardware endurance and serviceability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Demonstrating Berkeley Humanoid Lite: An Open-source, Accessible, and Customizable 3D-printed Humanoid Robot

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read hardware BOM, durability, stiffness and adjacent methods; not whole-robot runtime data. Header confirms v1. Editions/copies: [arXiv edition](http://arxiv.org/abs/2504.17249); [arXiv edition](https://arxiv.org/abs/2504.17249); [arXiv edition](https://arxiv.org/html/2504.17249).

**Who is behind it.** University of California,Berkeley developers present their own open-source humanoid. Header and developer tests read; funding acknowledgments not checked.

## Facts

- US actuator rows total $3,512 for 22 actuators; total $4,312 (81.4% analyst calculation). Exact excerpt: "$4,312" ([Table III, Bill-Of-Materials of a Humanoid Robot](https://arxiv.org/html/2504.17249)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Actuator repeatedly lifts 0.5 kg, 0.5 m pendulum -45 to +90 degrees at 0.5 Hz; backlash slightly increases. Exact excerpt: "60-hour durability test" ([IV-C Durability](https://arxiv.org/html/2504.17249)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Chi and coauthors argue that accessible components, desktop fabrication and modular design can broaden humanoid experimentation. No quantitative confidence level was stated in the passages examined. ^v1
- Importer assessment: cheap purchase components do not establish low lifecycle cost or safe extended operation; measure thermal duty, wear and system failures separately. This is an importer inference. ^v2

## Summary

Berkeley Humanoid Lite aims to make humanoid research hardware cheaper and easier to customize through modular actuators, printed cycloidal gearboxes and widely available components. Its US bill of materials totals $4,312, with the actuators accounting for most of that cost. This is a component-cost demonstration rather than a complete estimate of industrial production, assembly or lifetime maintenance. Actuator experiments investigate efficiency, stiffness, durability and consistency; the cited durability test repeatedly lifts a pendulum over sixty hours, with backlash increasing slightly. That endpoint is useful evidence about one mechanism under a particular load, but it does not establish sustained whole-robot operation, thermal reliability or performance after impacts. The hardware can lower entry costs for experimentation while leaving reliability, workload and integration costs to be measured for each intended deployment. Its customization mechanism is structural: self-contained actuator modules permit changes in link lengths and joint arrangements without redesigning a complicated transmission network. Printed components and readily sourced electronics make replication more approachable, while component-cost differences between markets demonstrate procurement dependence. The paper includes locomotion and teleoperation demonstrations, but these should remain distinct from its controlled actuator measurements. A successful demonstration shows an achievable behavior under the presented conditions; it is not a distribution of failures across long operating periods.

## Key numbers

- US actuator rows total $3,512 for 22 actuators; total $4,312 (81.4% analyst calculation). (Table III, Bill-Of-Materials of a Humanoid Robot; see Facts.)
- Actuator repeatedly lifts 0.5 kg, 0.5 m pendulum -45 to +90 degrees at 0.5 Hz; backlash slightly increases. (IV-C Durability; see Facts.)

## Methods and limits

Developer bill of materials and actuator bench tests plus robot demonstrations. Sixty-hour test is an actuator pendulum duty cycle, not whole-humanoid endurance; costs rounded and market-dependent. v1 header confirms April24,2025.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read hardware BOM, durability, stiffness and adjacent methods; not whole-robot runtime data. Header confirms v1. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- Specify actuator durability test rather than whole humanoid endurance. April 2025 date belongs work/BOM edition; unversioned HTML edition should be pinned using bib.

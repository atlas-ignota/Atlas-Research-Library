---
type: "source"
kind: "paper"
title: "A Benchmark of Dexterity for Anthropomorphic Robotic Hands"
author: ["Liconti, Davide","Zhou, Yuning","Toshimitsu, Yasunori","Hinchet, Ronan","Katzschmann, Robert K."]
issued: "2026-04-10"
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.09294v1"
arxiv: "2604.09294"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hand and tactile-sensor evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A Benchmark of Dexterity for Anthropomorphic Robotic Hands

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Exact arXiv v1 taxonomy/consolidation, scoring and user-study and embodiment results text.

**Provenance.** ETH Zurich developer benchmark preprint, found through the imported draft; inspected exact arXiv v1.

**Who is behind it.** Liconti and colleagues develop the benchmark and test controlled ORCA hand configurations. Their design choices define the measured dexterity and favor specific task geometries.

## Facts

- Confirmed 12 manipulation plus six grasp tasks. Manipulation uses scaffolds; this is a deliberately constrained suite. Exact checked wording: "12 manipulation tasks" (§IV-A;§IV-B; as of 2026-04-10 v1; original source). ^f1
- Confirmed six humans with three trials per task; four robot configurations are controlled variants of the same ORCA hand, with differing unlocked joints, not four independent designs. Exact checked wording: "Six participants" (§V-A User study;§V-B Benchmark results; as of 2026-04-10 v1; original source). ^f2

## Views

- The authors argue that scaffolded tasks and human-relative scoring make dexterity comparisons more interpretable. The inspected results compare hand configurations within a teleoperated system; they do not establish autonomous deployment readiness. ^v1

## Summary

POMDAR turns grasp and manipulation taxonomies into a practical dexterity benchmark. It consolidates related patterns into a compact suite of constrained tasks, aiming for objective measurements rather than subjective judgments about how closely motion resembles a human pattern. Scaffolded vertical, horizontal and rotation tasks limit compensatory motions, while grasp tasks assess stable holding under rotation. The score combines progress or correctness with a speed component referenced to human completion times.

The human baseline comes from six participants using their right hands, each completing three trials per task. Their recorded movements provide a reference for task interpretation and timing. The robot results compare four configurations of one ORCA hand, changing which joints and fingers can move. The source explicitly cautions against reading those variants as a general mapping from degree-of-freedom counts to capability across all hands. The robot hand is mounted on a manipulator and evaluated through teleoperation.

The key contribution is a reproducible way to make dexterity tests more specific and comparable. The result still depends on the combined mechanical embodiment, interface, operator and task scaffolds. A hand doing well in this suite has not thereby demonstrated general autonomous manipulation, sustained industrial throughput or independent adaptation to arbitrary environments. Cross-platform comparisons and autonomous policy evaluations would answer different questions. The controlled embodiment experiment can guide research design while leaving those broader deployment claims open.

## Key numbers

- 12 manipulation tasks plus six grasp tasks (§IV-A/B).
- Six human participants, three trials per task; four ORCA configurations (§V-A/B).

## Methods and limits

Taxonomy-driven benchmark with scaffolded tasks, small human baseline and teleoperated single-platform embodiment study. Not an autonomous-policy or independent-platform comparison.

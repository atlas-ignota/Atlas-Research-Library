---
type: source
kind: paper
title: "CrossSafe: Towards Cross-Embodiment Latent Safety Filters"
author: ["Tabbara, Ihab", "Yang, Yuxuan", "Sibai, Hussein"]
issued: 2026-09-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.28984"
accessed: "2026-10-12"
tier: 2
arxiv: "2609.28984"
version-read: "v2 (2026-09-30)"
license: "CC BY 4.0"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/CrossSafe - Transferable Safety Representations with Residual Collisions.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# CrossSafe: Towards Cross-Embodiment Latent Safety Filters

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract, introduction, selected evaluation setup/metrics and conclusion; no full-paper/appendix audit.

**Who is behind it.** Washington University in St. Louis computer-science authors evaluating their own filter.

## Facts

- Five simulated bimanual embodiments and five tasks use leave-one-embodiment-out safety training. "five bimanual robot embodiments" (Abstract; introduction). As of 2026-09-30. original [Source](https://arxiv.org/html/2609.28984v2). ^f1
- Evaluation always inserts an on-path obstacle omitted by the nominal planner. "plans excluding the added obstacle" (V-A). As of 2026-09-30. original [Source](https://arxiv.org/html/2609.28984v2). ^f2

## Views

- Tabbara and colleagues propose morphology-conditioned transfer; explicitly acknowledge no formal safety guarantee. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2609.28984v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

CrossSafe shares a learned safety critic and intervention policy across differently structured manipulators while preserving body-specific information. Frozen pretrained encoders supply observations; additional link features and geometric attention support safety decisions. Experiments deliberately obstruct a nominal planner that ignores the obstacle. The safety-training holdout therefore tests transfer within this constrained simulator protocol. It does not demonstrate general obstacle-aware planning or unrestricted transfer from an entirely unseen robot. Encoders may previously have encountered held-out embodiments. The conclusion acknowledges substantial residual collisions and absent formal guarantees. These boundaries make the work useful for investigating reusable safety representations, while leaving deployment assurance and physical validation open.

The supplied draft additionally reports collision-rate reductions alongside reduced task success and a worsening collision result for held-out Piper. It warns that average improvement is not universal safe transfer. Its latency comparison distinguishes a simulated 25 Hz control loop from approximately 73 ms complete inference, leaving real-time deployment unresolved. Collision-force averaging includes zeroes for collision-free episodes and does not measure maximum impact. The draft also notes that simulator exclusions affect denominators, held-out embodiments may have appeared during encoder pretraining, and the gripper remains under nominal control. These additional details were not all independently checked in this pass; they should remain attributed pending closer result and appendix review.

## Key numbers

- 5 embodiments; 5 tasks (introduction).

## Methods and limits

- Simulator comparisons; nominal baseline excludes added obstacle.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two draft facts checked in primary text.
- Keep only selected checked statements; other draft numerical claims not independently checked here.

Current bibliographic and retraction status is recorded in frontmatter; this organizer did not rerun those checks.

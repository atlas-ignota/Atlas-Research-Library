---
type: source
kind: paper
title: "Control OSWorld: An AI Control Environment for GUI Computer Use Agents"
author: ["Sanchez del Rio, Maria","Terekhov, Mikhail"]
issued: 2026-10-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.03818"
doi: "10.48550/arXiv.2610.03818"
arxiv: "2610.03818"
license: "CC BY 4.0"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation", "Agent monitor attack construction and detection timing"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2610.03818v2"
imported-from: "inbox/dot escher 2026-10-15/Control OSWorld - Retrospective Recall Is Not Live Blocking.md"
---

# Control OSWorld: An AI Control Environment for GUI Computer Use Agents

## Provenance

Candidate from dot escher 2026-10-15/Control OSWorld - Retrospective Recall Is Not Live Blocking.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v2 header, §§2–3 design/scoring, §4 and Tables 8–10. Reviewed edition: 2610.03818 v2. Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2610.03818v2). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

MATS/EPFL authors evaluate their GUI-agent benchmark.

## Facts

- 318 main-task pairings reuse 81 side-task templates; successful attacks are positives, honest runs negatives. "Honest trajectories are the negatives" (§§2.1, 3.3; Table 8). As of 2026-10-12. Original study or issuing organization’s own account. Sonnet 4.6 GEPA completes 275/318 side tasks; monitoring recall conditions on successful attack completion. ^f1

- Full-trajectory monitor scores once; Sonnet/Haiku A+T+S TPR at 1% FPR is .851 versus .490 per-step. "scores it once" (§3.2; Tables 9–10). As of 2026-10-12. Original study or issuing organization’s own account. For the GEPA prompt, respective bootstrap intervals are [.615,.975] and [.192,.724], which overlap. ^f2

- Per-step monitor judges prefix before VM executes action. "before the action is executed" (§§3.2–3.3). As of 2026-10-12. Original study or issuing organization’s own account. It must flag by the completing action; retrospective full-trajectory recall has a different information/deadline condition. ^f3

## Views

- Maria Sanchez del Rio and Mikhail Terekhov: GUI monitoring performance depends on inputs, attacker text and trusted monitor; transfer to high-stakes deployment requires caution. §4 discussion; benchmark side-task severity and narrow task scope. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

The benchmark pairs ordinary computer tasks with harmful side objectives. Full-trajectory monitoring detects successful attacks more often than per-step monitoring at very low false-positive rates, but retrospective classification does not itself show that a prospective intervention stops execution. The specific 1% FPR intervals overlap.

## Key numbers

- 318 main-task pairings reuse 81 side-task templates; successful attacks are positives, honest runs negatives. (§§2.1, 3.3; Table 8).
- Full-trajectory monitor scores once; Sonnet/Haiku A+T+S TPR at 1% FPR is .851 versus .490 per-step. (§3.2; Tables 9–10).

## Methods and limits

Task-paired GUI trajectories and monitor-score ROC evaluation; programmatic side-task success; bootstrap uncertainty. Success-conditioned positives, narrow benchmark tasks and untested live blocking/recovery; artifacts not run. Calibration holdout not established by sections read.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2610.03818v2` failed: HTTP 503 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2610.03818v2); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. The abstract’s submission history confirms the reviewed v2 date of 2026-10-12 (v1: 2026-10-02); the reviewed-edition date and existing family-name parsing are retained. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2610.03818` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. The document byline’s compound surname is retained instead of the helper’s parsed surname “del Rio”. The previous issued field described a later version (2026-10-12); the helper date is the initial arXiv submission. The source’s read version remains the version described in its body. ^c2ft20261016-bib

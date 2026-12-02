---
type: source
kind: paper
title: "Can you trust your Agent? The Effect of Out-of-Distribution Detection on the Safety of Reinforcement Learning Systems"
author: ["Haider, Tom", "Roscher, Karsten", "Herd, Benjamin", "Schmoeller Roza, Felippe", "Burton, Simon"]
issued: 2024-04-08
publisher: "Proceedings of the 39th ACM/SIGAPP Symposium on Applied Computing"
link: "http://dx.doi.org/10.1145/3605098.3635931"
accessed: "2026-10-12"
tier: 1
doi: "10.1145/3605098.3635931"
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "https://creativecommons.org/licenses/by/4.0/"

imported-from: "dot 2026-10-12/Can You Trust Your Agent - OOD Detection Needs a Timely Safe Fallback.md"
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3605098.3635931"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
full-text-checked: 2026-10-13
---

# Can you trust your Agent? The Effect of Out-of-Distribution Detection on the Safety of Reinforcement Learning Systems

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Published open PDF: title/rights, introduction and assumptions, experiment setup and selected safety results in Section 6.

**Who is behind it.** The published byline affiliates the authors with Fraunhofer IKS. This is a research evaluation of runtime safety, not a humanoid vendor deployment report.

## Facts

- The simulated robot experiment uses the FetchPickAndPlace environment, a pick-and-place task with a seven-degree-of-freedom arm. "FetchPickAndPlace" (Section 6 and Figure 3). As of 2024. Original source. [Source](https://eprints.whiterose.ac.uk/id/eprint/230127/1/3605098.3635931.pdf). ^f1
- The tested counterfactual safe fallback stops actuator commands by applying a no-op action. "simply apply no-op" (Section 6.3, safety-relevant detection evaluation). As of 2024. Original source. [Source](https://eprints.whiterose.ac.uk/id/eprint/230127/1/3605098.3635931.pdf). ^f2

## Views

- The authors argue that ordinary OOD detector discrimination is insufficient evidence of safety: detection must happen while an effective fallback can still avert a dangerous state. Confidence/weight is limited by the reading scope above. [Source](https://eprints.whiterose.ac.uk/id/eprint/230127/1/3605098.3635931.pdf). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The paper distinguishes an OOD detector's statistical discrimination from its ability to prevent a defined harm. The checked experiment uses a simulated Fetch pick-and-place robot and a specified fallback that stops actuator commands. Deterministic replay tests the latest point at which that intervention can still prevent an unsafe drop. Detection after the intervention deadline is inadequate even if it precedes the visible failure.

The supplied draft additionally reports five perturbations, 100 episodes per condition, conventional AUROCs near 0.9 and substantially different safety-specific operating characteristics. It describes one condition where even early fallback could prevent only a minority of critical episodes. Those results depend on the paper's labels and reachable recovery states; they are not deployment base rates or per-hour alarm frequencies. Threshold calibration on nominal validation data also does not guarantee episode-level false-alarm behavior.

The authors connect domain boundaries, possible unknowns, detector selection, thresholds and fallback to a safety argument. This is a valuable monitor-evaluation design, with narrow empirical scope. Exact counterfactual replay is available in deterministic simulation and is not automatically available in physical operation. Other hazards and controllers could change both deadlines and recoverability. The importer inspected selected published sections without executing code or establishing a universal safety guarantee.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Deterministic simulated replay and no-op intervention; effectiveness depends on the chosen task, perturbation and fallback.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts checked against primary text read in this session.
- Use publication year 2024; the checked PDF does not establish April 8 as the publication date.

Current bibliographic and retraction status is recorded in frontmatter; this organizer did not rerun those checks.

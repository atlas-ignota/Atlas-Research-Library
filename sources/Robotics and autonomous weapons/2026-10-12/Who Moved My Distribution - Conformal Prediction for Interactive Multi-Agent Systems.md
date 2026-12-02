---
type: source
kind: paper
title: "Who Moved My Distribution? Conformal Prediction for Interactive Multi-Agent Systems"
author: ["Binny, Allen Emmanuel", "Dixit, Anushri"]
issued: 2025-11-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.11567"
arxiv: "2511.11567"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Who Moved My Distribution? Conformal Prediction for Interactive Multi-Agent Systems

**Provenance.** An arXiv preprint (v1, 14 November 2025; filed under eess.SY). It is typeset in a proceedings template ("1–19", © the authors), but no venue is stated. The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` and read the v1 PDF's main text (§§1–6, Tables 1–2) and acknowledgements with `fetch-source`. It checked every quote. The appendices and any code were not examined. Lowered from tier 2 to 3: a short, simulation-only paper whose main value is one concept.

**Who is behind it.** Allen Emmanuel Binny (Electronics and Electrical Communication Engineering, IIT Kharagpur) and Anushri Dixit (Mechanical and Aerospace Engineering, UCLA). The acknowledgements suggest it formed part of a Master's thesis ("supporting the inclusion of this work in the author’s Master’s thesis"). There is no funding statement. Dixit co-authored earlier adaptive conformal prediction work for planning among dynamic agents, which the crowd-navigation paper [[Towards Generalizable Safety in Crowd Navigation via Conformal Uncertainty Handling]] also cites.

## Facts

- Concept: when an ego agent becomes uncertainty-aware, "the surrounding agents respond to this change, leading to a distribution shift which we call endogenous distribution shift" (Abstract). Calibration data gathered under the old controller may then no longer describe deployment. ^f1
- Convergence is conditional. Iterated calibration converges only if conformal prediction and the MPC planner are both Lipschitz (Assumptions 1 and 3) with a combined constant below one. The combined map then "is a contraction mapping on the space of trajectory distributions" (Theorem 5). ^f2
- The headline needs unpacking. The abstract claims "an overall improvement in success rates of up to 9.6% compared to other conformal prediction-based baselines". In the three-agent table, success is 88.50% for one-shot calibration (BCP), 87.50% for iterative calibration (ICP) and 97.00% for iterative calibration with predictor retraining (ISCP) (Table 2). The 9.6% is ISCP's relative gain (8.5 percentage points); plain ICP does slightly worse than the baseline. ^f3
- Misdetection against a 10% target with three agents: BCP 40.40%, ICP 11.03%, ISCP 7.10% (Table 2), so ICP slightly exceeds its target. The authors say BCP, "now overly optimistic in its behavior, fails to meet the desired misdetection coverage" (§5.2). With two agents (15% target) BCP is overly conservative, with 0.30% misdetection and deadlocks (Table 1). ^f4
- Stability: ICP converged in four iterations, but "if we run ICP for more iterations, the prediction sets start changing again, indicating that the fixed-point for ICP is unstable" (§5.2). ^f5
- Simulation only, with two or three agents and 200 test trajectories in the two-agent case (§5.1). The authors "seek to deploy the theory presented on physical robotic platforms for real-world applications" (§6). ^f6

## Views

- **Binny and Dixit: one-shot calibration fails in both directions.** "In both cases, the unmodeled distribution shift causes the baseline to be either too optimistic or too conservative" (§5.2). They recommend recalibrating on data collected under the deployed controller. ^v1
- **The authors: the method needs tuning.** They note that "the use of smoothing filters for prediction sets requires some hyperparameter tuning" (§6). ^v2

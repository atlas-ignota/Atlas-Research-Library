---
type: source
kind: paper
title: "Closing the Loop on Runtime Monitors with Fallback-Safe MPC"
author: ["Sinha, Rohan", "Schmerling, Edward", "Pavone, Marco"]
issued: 2023-09-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2309.08603"
arxiv: "2309.08603"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link","Runtime failure detection and recovery for robot policies","Humanoid robot functional safety and certification","Robot recovery skills, rollback and human assistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Closing the Loop on Runtime Monitors with Fallback-Safe MPC

**Provenance.** An arXiv preprint (v1 15 September 2023 per `bib`; the v2 read here is stamped 18 September 2023). The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` (verified, not retracted), read the v2 PDF's main text with `fetch-source`, and checked all five quoted facts; all held. The appendix proofs were not read. Lowered from tier 1 to 2: a 2023 method paper with simulation results only.

**Who is behind it.** Rohan Sinha, Edward Schmerling and Marco Pavone, Department of Aeronautics and Astronautics, Stanford. "The NASA University Leadership initiative (grant #80NSSC20M0163) provided funds" (title-page footnote). An academic robotics-control paper with no commercial interest.

## Facts

- Core idea: they introduce "the safe recovery set, a safe subset of the state space that is invariant under a recovery policy that does not rely on the ML-enabled perception or a full state estimate", and keep a fallback into it feasible at all times (§I, Contributions). This addresses the observation that "naively executing a specified fallback (e.g., landing the drone) can introduce additional hazards" (§I). ^f1
- Key assumption: the fallback's own sensing must stay reliable; "we assume that the remaining information is accurate for all time" (Assumption discussion, §III). ^f2
- The distribution-shift term in the end-to-end guarantee cannot be tightly bounded "without further assumptions" (§IV). Corollary 1 gives conditions under which matching calibration and deployment removes it. ^f3
- Evaluation: the perception model is trained on "4 × 10^4 labeled images" from clear mornings; the runtime monitor is calibrated on a small set of trajectories and evaluated "on 900 test trajectories" in a photo-realistic aircraft-taxiing simulator (§V). Simulation only. ^f4
- Limitation: "our framework currently does not permit a switch back to nominal operations after a fault occurs" (§VI). ^f5

## Views

- **Sinha, Schmerling and Pavone: do not assume a catch-all fallback.** Their framework ensures "the safety of the fallback strategy, i.e., we do not assume the existence of a "catch-all" fallback" (§I). Existing work, they argue, uses fallbacks "naively assumed to always be safe, like a hand-off to a human" (Related Work). ^v1
- **The authors: certification can be far cheaper than retraining.** The method certifies safety "with orders of magnitudes fewer samples than required to retrain the perception network when we deploy in a novel context" (Abstract). Shown in simulation. ^v2

## Summary

Robots that rely on learned perception fail when inputs drift out of distribution; in the paper's example, rain makes a taxiing aircraft's runway estimates collapse. The authors combine three pieces. A robust model-predictive controller uses perception estimates in normal operation but always keeps a feasible plan into a "safe recovery set" that needs no learned perception. A conformal-prediction-calibrated monitor detects when perception errors exceed what the controller tolerates. Together they give an end-to-end guarantee that state and input constraints hold with high probability. Crucially, the fallback itself must be planned: landing a drone into trees or a road is not safe, so the controller modifies normal operation to keep a safe landing reachable. The guarantee needs reliable fallback sensors, some out-of-distribution calibration examples, and a match between calibration and deployment conditions. The system cannot return to normal operation after a fault.

## Key numbers

- 4 × 10^4 training images (clear mornings); 900 test trajectories (§V). See ^f4.

## Methods and limits

- Simulation only (aircraft taxiing; quadrotor illustrations), with no hardware results. The quadrotor examples assume perfect fault detection, per the dot's reading; the importer did not re-check this.
- The guarantees rest on bounded disturbances, accurate dynamics models, initial feasibility and the assumption that fallback sensing is accurate for all time (^f2).

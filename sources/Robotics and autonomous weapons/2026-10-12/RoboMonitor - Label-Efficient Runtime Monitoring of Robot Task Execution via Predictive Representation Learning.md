---
type: source
kind: paper
title: "RoboMonitor: Label-Efficient Runtime Monitoring of Robot Task Execution via Predictive Representation Learning"
author: ["Ajith, Abhiroop", "Narayanan, Gokul", "Coelho, Kyle", "Zhao, Tingji", "Shahapurkar, Yash", "Zhu, Brian", "Erdogan, Melih", "Krubasik, Ted", "Chamzas, Constantinos", "Solowjow, Eugen"]
issued: 2026-09-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.30715"
arxiv: "2609.30715"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# RoboMonitor: Label-Efficient Runtime Monitoring of Robot Task Execution

**Provenance.** An arXiv preprint (v1, 25 September 2026), with no venue stated. The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` and read the full v1 PDF (§§I–VII, Tables I–II) with `fetch-source`. It checked every quote. No code or data release was examined.

**Who is behind it.** Nine of the ten authors are with Siemens Corporation, USA. Abhiroop Ajith did the work as a Siemens intern. Ajith and Constantinos Chamzas are with the ELPIS Lab at Worcester Polytechnic Institute; Chamzas is listed only there. There is no acknowledgements, funding or competing-interest section. This is an industrial-automation vendor's research on its own workcells and orchestration stack, and the developers run all the evaluations.

## Facts

- Pre-training data: "We pre-train RoboMonitor on 25 hours of multi-camera robot trajectories collected during policy development, spanning 12 manipulation tasks and two robot embodiments" (§V-A). Of the four monitored tasks, "Reel Packing and Electronic Component Insertion are represented in the self-supervised corpus, whereas Toolbox Sorting and Humanoid Grasping are absent. All four tasks are included during supervised fine-tuning" (§V-A). ^f1
- Offline benchmark: "comprising 66 episodes and 7,022 observation windows", which the authors built deliberately: "We construct this benchmark to stress-test execution monitoring" (§V-B). Results are means over two fine-tuning seeds (Table I). Windows overlap and come from 66 episodes, so they are not independent samples. ^f2
- Label efficiency is uneven. With 52 labelled episodes, RoboMonitor reaches 93.09% phase accuracy, but "RoboMonitor obtains 45.87% failure AP, below Robometer’s 59.39%" (§VI-A, Table I). With 100 episodes, its failure AP is 72.01%, above both baselines (Table I). A few-shot Gemini Robotics ER 2 baseline scores 74.67% phase accuracy and 32.53% failure AP (Table I). ^f3
- Closed loop, real Reel Packing (40 trials): 18 failure events, 15 detected, 13 of the 15 attempted recoveries succeeded, and 35/40 trials were completed. In simulated Toolbox Sorting: 11/12 detected, 11/11 recovered, 39/40 completed (Table II). The authors put the real case as "Thus, 13 of the 18 encountered failures are detected and autonomously recovered (72.2%)" (§VI-C). ^f4
- False triggers and latency: "No false recovery triggers are observed in either setting", and "Inference takes approximately 180–200 ms per observation window" (§VI-C). Recovery is not learned: the orchestrator uses the monitor "to track execution progress and trigger predefined recovery behaviors" (§V-D). ^f5
- Baseline confound: "RoboMonitor uses a separate frozen visual/context branch and associated fusion and readout modules, which are absent from the Qwen3-VL and Robometer baselines" (§V-C). Gains therefore mix the pre-training effect with extra architecture. ^f6

## Views

- **Ajith et al. (Siemens): pre-training buys label efficiency for phase tracking.** "RoboMonitor therefore achieves competitive phase recognition with fewer labeled episodes on this benchmark" (§VI-A). They concede: "The low-label advantage is clearest for phase recognition and completion; stronger failure detection is observed at the larger budget" (§VI-A). ^v1
- **The authors: a monitor should be separate from the controller.** "RoboMonitor is decoupled from the underlying control policy at deployment", so it can watch end-to-end policies or orchestrated skills without access to their internals (§II). This contrasts with the white-box probing in [[SAFE - Multitask Failure Detection for Vision-Language-Action Models]]. ^v2
- **The authors: next steps include calibrated abstention.** Conformal methods "could provide calibrated uncertainty for deciding when the system should abstain, request additional observations, or involve a human operator" (§VII). They also note the model "assigns one global execution phase to each timestep", so it cannot represent two arms doing different things at once (§VII). ^v3

## Summary

RoboMonitor is a vision-language execution monitor for industrial manipulation. It reports the current task phase, whether the robot has failed, and whether the task is complete, from camera images and the instruction alone. Siemens pre-trains its visual encoder on 25 hours of existing robot logs to predict future visual features from the robot's commands. That needs no monitoring labels. A Qwen3-VL-4B monitor is then fine-tuned with labels at every step of each observation window plus consistency penalties, which reduces flickering phase estimates.

With only 52 labelled episodes it tracks phase better than baselines given 100. Its failure detection at that budget is worse than a reward-model baseline, and it only leads with 100 episodes. In closed loop, wired to an orchestrator that triggers pre-written recovery routines, the real reel-packing cell completed 35 of 40 trials. 13 of 18 failures were caught and fixed, with no false recovery triggers.

The paper is unusually explicit about its denominators: failures detected, recoveries attempted, recoveries succeeded and trials completed are reported separately. The closed-loop results have no comparison monitor, so they show the integrated system works, not that this monitor beats alternatives. Zero false triggers in 40 trials is not evidence of a near-zero false-trigger rate. Detection here is tied to a response, unlike most papers in this cluster; compare the detection-only [[Unpacking Failure Modes of Generative Policies - Runtime Monitoring of Consistency and Progress]] and the response-agnostic [[SW Watchdog - ROS 2 software watchdogs]].

## Key numbers

- 25 h pre-training data, 12 tasks, 2 embodiments (§V-A; ^f1).
- Benchmark: 66 episodes, 7,022 windows, 2 seeds (§V-B; ^f2).
- 52 episodes: phase accuracy 93.09%, failure AP 45.87% (Robometer 59.39%); 100 episodes: failure AP 72.01% (Table I; ^f3).
- Real Reel Packing: 15/18 detected, 13/15 recovered (13/18 = 72.2% of failures), 35/40 completed, 0 false triggers (Table II; ^f4, ^f5).
- 180–200 ms per window (§VI-C; ^f5).

## Methods and limits

- Importer's arithmetic, not the authors': with 0 false triggers in 40 trials, a standard 95% upper bound on the per-trial false-trigger rate is about 3/40, or 7.5%, in each setting.
- No closed-loop comparison against another monitor; recoveries are predefined, not learned (^f5).
- Baselines lack RoboMonitor's extra frozen branch (^f6). Two of four tasks were in the pre-training corpus (^f1).
- Small failure counts (18 real, 12 simulated). Benchmark constructed by the developers (^f2). No independent replication.

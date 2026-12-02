---
type: topic
title: "Robot evaluation inputs, supervision and resource accounting"
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Robot evaluation inputs, supervision and resource accounting

**Scope.** Guards, information access, reset ownership, known fault signals, evaluation labour, configuration matching and success-conditioned cost. Other experimental validity evidence remains in [[Robot policy evaluation]].

## Overview

- **Inspect Robots mediates actions, so its score describes the guarded system.** Inputs supplied to other compared systems also differ. [Inspect intervention boundary (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Inspect%20Robots%20-%20Evaluation%20Infrastructure%20and%20Guarded%20Behavior.md)
- **XPolicyLab leaves physical execution and reset responsibility with the client.** Retry bookkeeping is a narrower contract. [XPolicyLab ownership (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/XPolicyLab%20-%20Stateful%20Retry%20Contracts%20Do%20Not%20Specify%20a%20Safe%20Physical%20Stop.md)
- **Agent as Policy reports costs conditional on successful trials.** Hardware, failed attempts and operator inputs need separate accounting. [Agent-policy cost boundary (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Agent%20as%20Policy%20for%20Robotic%20Manipulation%20-%20Capability%20and%20Resource%20Boundaries.md)

- **ENPIRE and RoboCoach retain prepared human inputs.** Xiao and colleagues freeze safety, reset and verification interfaces after human environment assessment; Liu and colleagues retain demonstration collection and human safety checks. [Xiao 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/ENPIRE%20-%20agentic%20robot%20policy%20self-improvement.md) [Liu 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/RoboCoach%20-%20world%20models%20as%20active%20coaches.md)

## Facts

### Inputs, supervision, faults and resource accounting

| Proposition | Evidence and how well established |
|---|---|
| A guarded system's score is not an unmediated policy score. | Inspect Robots can modify/reject actions or abort trials. An Unexpected Robot Policy's 22.48% simulated score uses task recipes and scoring descriptions absent from comparison configurations, preventing a clean matched-input superiority inference. [Inspect intervention boundary (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Inspect%20Robots%20-%20Evaluation%20Infrastructure%20and%20Guarded%20Behavior.md) [Input-comparison boundary (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/An%20Unexpected%20Robot%20Policy%20-%20Simulation%20Rank%20and%20Hardware%20Safety.md)
| Retry bookkeeping leaves physical responsibilities elsewhere. | XPolicyLab caches retry results while execution, resets and physical safety remain with the environment client. Stateful retry contracts therefore do not specify a safe robot stop. [XPolicyLab ownership (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/XPolicyLab%20-%20Stateful%20Retry%20Contracts%20Do%20Not%20Specify%20a%20Safe%20Physical%20Stop.md)
| Known signaled faults differ from novel diagnosis. | ARIAC enumerates four challenge families, including machine-readable conveyor and gripper failures. This specifies known fault handling; it does not test general unknown-hazard diagnosis. [ARIAC fault signals (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/ARIAC%20Agility%20Challenges%20-%20Fault%20Signals%20and%20Best-Run%20Scoring.md)
| Historical bugs reveal test gaps without an incidence denominator. | ROBUST ROS contains 221 bugs from seven purposively selected systems. Fifteen of 156 fixed startup/runtime bugs accompany tests; the corpus does not estimate ROS-wide failure rates or the causal effect of adding tests. [Historical bug sample (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/ROBUST%20ROS%20Bugs%20-%20Regression%20Tests%20and%20Generalization%20Limits.md)
| Successful-trial costs omit failed attempts and infrastructure. | Agent as Policy reaches at least 80% success in seven of eight selected configurations with five or ten trials each. Its time/API means condition on success and omit hardware and operator costs. CostNav tests seven methods in one hundred simulated delivery episodes and scales passenger-vehicle injury costs by robot mass; those financial assumptions lack operational calibration. [Agent-policy cost boundary (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Agent%20as%20Policy%20for%20Robotic%20Manipulation%20-%20Capability%20and%20Resource%20Boundaries.md) [CostNav financial model (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/CostNav%20A%20Navigation%20Benchmark%20for%20Real-World%20Economic-Cost%20Evaluation%20of%20Physical%20AI%20Agents.md)
| Technology readiness differs from manufacturing and integration readiness. | Manufacturing Measurement distinguishes those readiness targets and records equipment, integration, maintenance and expertise barriers. This is a qualitative landscape rather than a causal estimate of an intervention's effectiveness. [Measurement context (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Manufacturing%20Robotics%20Measurement%20-%20Deployment%20Context%20and%20Testbed%20Gaps.md)
| Curation and adaptation retain hidden work. | Deployment-Time Reliability ignores demonstration interactions in influence rankings and gives influence-computation cost comparable to training. SimEX's adaptation uses five-trial workflows and human resets; the disturbance-observer study assumes slowly varying disturbances and pauses world-model simulation during planning. These qualify evaluation cost and unattended-operation claims. [Curation effort (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Deployment-Time%20Robot%20Reliability%20-%20Curation%20and%20Planning%20Limits.md) [Reset-assisted adaptation (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/SimEX%20Simulation-Integrated%20Robotics%20AutoResearch.md) [Observer/planning assumptions (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Tackling%20Sim-to-Real%20Mismatch%20Through%20Sampling-Based%20Disturbance%20Observers%20From%20Analytical.md)
| Performance and latency can be measured at different configurations. | Dense-to-MoE's 42.0%/46.7% success comparison uses 40% deactivation, while its 236/212 ms batch-one latency comparison uses 50%. Do not join them into one measured operating point. [Configuration mismatch (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Dense%20to%20MoE%20Adaptation%20for%20Compact%20Vision%20Language%20Action%20Policies.md)
| Physical access differs from autonomous work at the destination. | LadderMan succeeds 9/10, 6/10 and 7/10 on three physical ladders. On-ladder work tracks teleoperated upper-body targets while another policy stabilizes the lower body; it does not demonstrate autonomous maintenance planning or long-duration deployment reliability. [LadderMan protocol (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/LadderMan%20Learning%20Humanoid%20Perceptive%20Ladder%20Climbing.md)
| Loss-of-link tests may preserve most required information. | Warehouse coordination simulates 100 episodes per policy over 20–100 robots with four groups. Communication loss affects only exchange between groups; within-group current state remains available. Completion under that outage does not establish robustness to complete cloud or sensing loss. [Warehouse outage scope (f1, f2)](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Warehouse%20Robot%20Coordination%20under%20Communication%20Loss.md)
| Commercial independence is a claim requiring further evidence. | Robocurve reports a $10M seed round, independence from frontier-lab direction and a $500k academic offer. Company publicity is evidence of those announcements rather than an audit of independence or actual disbursement. [Evaluator institution (f1, f3, f5)](../sources/The%20field/2026-10-12/Robocurve%20raises%20%2410M%20to%20independently%20evaluate%20frontier%20AI%20in%20the%20physical%20world.md)

- Uno and colleagues' lunar-habitat analogue reports alignment success two of three in each direction and says the system was not fully autonomous; Earth field tasks do not demonstrate autonomous lunar construction. [Robot-Assisted Deployment and Maintenance of Inflatable Modules for Lunar Habitation: A Field Demonstration f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Robot-Assisted%20Deployment%20and%20Maintenance%20of%20Inflatable%20Modules%20for%20Lunar.md)

- **Wang et al. (2026-08-15).** Curves stop at the "best checkpoint"; most methods' clocks start at the first checkpoint, whereas HIL-SERL retains recorded optimization-window time (§4; August 2026; original protocol). [Wang et al. 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Max-Q%20Selective%20Imitation%20for%20Human-in-the-Loop%20Online%20Robot%20Learning.md)

- **Fuhrer et al. (2026-10-08).** During crater traverses "the robot was teleoperated" and commands adjusted to escape loose regolith (§IV-A). (§IV-A; as of 2025; original source). [Fuhrer et al. 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Toward%20Lunar%20Legged%20Robots%20Field%20Deployment%20Lessons%20at%20LUNA.md)

### Prepared learning and evaluation interfaces

- Lang and colleagues’ EmbodiRSI evaluates 14 subtasks individually across three workspaces, rather than complete tidying sequences. Reported gains therefore concern prepared subtask evaluations. [Lang 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/EmbodiRSI%20-%20data-efficient%20robot%20adaptation.md)

- Xiao and colleagues’ ENPIRE uses human assessment to construct environments, then freezes safety, reset and verification interfaces. Policy/training-code modification remains inside those prepared physical boundaries. [Xiao 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/ENPIRE%20-%20agentic%20robot%20policy%20self-improvement.md)

- Liu and colleagues’ RoboCoach retains human demonstration collection and safety checks while predicted failures direct adapter training. The 2026 hardware gains establish assisted improvement within those supervision arrangements. [Liu 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/RoboCoach%20-%20world%20models%20as%20active%20coaches.md)

## Views

### Physical recursive-improvement criteria

- Zhou and colleagues’ survey finds no demonstration satisfying its definition of physical recursive self-improvement. This taxonomy-dependent literature conclusion does not establish absence of undisclosed qualifying systems. [Zhou 2026 v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Who%20Improves%20the%20Robot%20-%20physical%20recursive%20self-improvement.md)

## Contradictions

Different populations, methods and endpoints are retained with their sources; they do not supply interchangeable rates.

## Key numbers

Numbers remain attached to the relevant study and denominator in Facts.

## Open questions

## Gaps

The source-specific assumptions, samples and observation windows remain attached to the transferred claims. This organizing pass read source notes rather than independently re-verifying primary documents. See [[Robot policy evaluation]] for adjacent evidence and questions.

## Sources

- [Agent as Policy for Robotic Manipulation](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Agent%20as%20Policy%20for%20Robotic%20Manipulation%20-%20Capability%20and%20Resource%20Boundaries.md) · tier 1 · paper · 2026-09-11
- [An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/An%20Unexpected%20Robot%20Policy%20-%20Simulation%20Rank%20and%20Hardware%20Safety.md) · tier 1 · paper · 2026-09-21
- [Deployment-Time Reliability of Learned Robot Policies](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Deployment-Time%20Robot%20Reliability%20-%20Curation%20and%20Planning%20Limits.md) · tier 1 · paper · 2026-03-12
- [Inspect Robots: Evaluating the Capabilities and Safety of Embodied AI](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Inspect%20Robots%20-%20Evaluation%20Infrastructure%20and%20Guarded%20Behavior.md) · tier 1 · paper · 2026-10-05
- [Research opportunities for advancing measurement science for manufacturing robotics](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Manufacturing%20Robotics%20Measurement%20-%20Deployment%20Context%20and%20Testbed%20Gaps.md) · tier 1 · report · 2024-06-07
- [ROBUST: 221 bugs in the Robot Operating System](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/ROBUST%20ROS%20Bugs%20-%20Regression%20Tests%20and%20Generalization%20Limits.md) · tier 1 · paper · 2024-03-23
- [SimEX: Simulation-Integrated Robotics AutoResearch](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/SimEX%20Simulation-Integrated%20Robotics%20AutoResearch.md) · tier 1 · paper · 2026-09-30
- [Tackling Sim-to-Real Mismatch Through Sampling-Based Disturbance Observers: From Analytical Models to Learned World Models](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Tackling%20Sim-to-Real%20Mismatch%20Through%20Sampling-Based%20Disturbance%20Observers%20From%20Analytical.md) · tier 1 · paper · 2026-10-04
- [CostNav: A Navigation Benchmark for Real-World Economic-Cost Evaluation of Physical AI Agents](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/CostNav%20A%20Navigation%20Benchmark%20for%20Real-World%20Economic-Cost%20Evaluation%20of%20Physical%20AI%20Agents.md) · tier 2 · paper · 2025-11-25
- [Dense to MoE Adaptation for Compact Vision Language Action Policies](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Dense%20to%20MoE%20Adaptation%20for%20Compact%20Vision%20Language%20Action%20Policies.md) · tier 2 · paper · 2026-09-15
- [EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/EmbodiRSI%20-%20data-efficient%20robot%20adaptation.md) · tier 2 · paper · 2026
- [ENPIRE: Agentic Robot Policy Self-Improvement in the Real World](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/ENPIRE%20-%20agentic%20robot%20policy%20self-improvement.md) · tier 2 · paper · 2026
- [Hierarchical Multi-agent Reinforcement Learning for Warehouse Robot Coordination under Communication Loss](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Warehouse%20Robot%20Coordination%20under%20Communication%20Loss.md) · tier 2 · paper · 2026-09-27
- [LadderMan: Learning Humanoid Perceptive Ladder Climbing](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/LadderMan%20Learning%20Humanoid%20Perceptive%20Ladder%20Climbing.md) · tier 2 · paper · 2026-06-04
- [RoboCoach: World Models as Active Coaches for Compositional Robot Skills](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/RoboCoach%20-%20world%20models%20as%20active%20coaches.md) · tier 2 · paper · 2026
- [Robot-Assisted Deployment and Maintenance of Inflatable Modules for Lunar Habitation: A Field Demonstration](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Robot-Assisted%20Deployment%20and%20Maintenance%20of%20Inflatable%20Modules%20for%20Lunar.md) · tier 2 · paper · 2026-09-28
- [Toward Lunar Legged Robots: Field Deployment Lessons at LUNA](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Toward%20Lunar%20Legged%20Robots%20Field%20Deployment%20Lessons%20at%20LUNA.md) · tier 2 · paper · 2026-10-08
- [Who Improves the Robot? Toward Physical Recursive Self-Improvement](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Who%20Improves%20the%20Robot%20-%20physical%20recursive%20self-improvement.md) · tier 2 · paper · 2026
- [XPolicyLab: A Unified Standard and Open Ecosystem for Robot Policy Evaluation and Deployment](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/XPolicyLab%20-%20Stateful%20Retry%20Contracts%20Do%20Not%20Specify%20a%20Safe%20Physical%20Stop.md) · tier 2 · paper · 2026-08-10
- [ARIAC 2025 documentation — Challenges and Scoring](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/ARIAC%20Agility%20Challenges%20-%20Fault%20Signals%20and%20Best-Run%20Scoring.md) · tier 3 · webpage · undated
- [Max-Q Selective Imitation for Human-in-the-Loop Online Robot Learning](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Max-Q%20Selective%20Imitation%20for%20Human-in-the-Loop%20Online%20Robot%20Learning.md) · tier 3 · paper · 2026-08-15
- [Robocurve raises $10M to independently evaluate frontier AI in the physical world](../sources/The%20field/2026-10-12/Robocurve%20raises%20%2410M%20to%20independently%20evaluate%20frontier%20AI%20in%20the%20physical%20world.md) · tier 3 · post · 2026-09-14

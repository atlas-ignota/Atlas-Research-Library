---
type: topic
title: "Real-time robot inference and network delay"
areas: ["Robotics and autonomous weapons"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Real-time robot inference and network delay

**Scope.** Latency-tolerant action policies, inference placement, radio-aware planning and simulated multi-robot networking. Platform responses to complete supervising-link loss and local stopping remain in [[Robot behaviour under latency and loss of link]].

## Overview

- **RTC and training-time action conditioning handle bounded inference delay in the tested tasks.** Delay ranges, training assumptions and wired-laboratory conditions remain part of the claim. [Real-Time Execution of Action Chunking Flow Policies f2, f5–f6](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md) [Training-Time Action Conditioning for Efficient Real-Time Chunking f4–f5](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Training-Time%20Action%20Conditioning%20for%20Efficient%20Real-Time%20Chunking.md)
- **Inference placement trades compute capacity against network and execution cost.** Offload or Overload measures task-dependent differences rather than a universal best location. [Offload or Overload: A Platform Measurement Study of Mobile Robotic Manipulation Workloads f3, f5](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md)
- **Network simulators and planners test narrower endpoints than safe service during an outage.** Isaac-Net models correlated staleness; warehouse and connectivity studies retain coordination or timing assumptions. [Network-in-the-Loop at Scale: GPU-Batched 5G Simulation for Massively Parallel Robot Learning f4–f6](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Network-in-the-Loop%20at%20Scale%20-%20GPU-Batched%205G%20Simulation%20for%20Massively%20Parallel%20Robot%20Learning.md) [Hierarchical Multi-agent Reinforcement Learning for Warehouse Robot Coordination under Communication Loss f1–f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Warehouse%20Robot%20Coordination%20under%20Communication%20Loss.md)

- **Liang and colleagues test observation cadence while actions continue between queries.** Their 2026 memory experiments include lower rates, jitter and dropout, without testing indefinite inference-service loss. [Liang 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Physical-Time%20Memory%20-%20Sparse%20Observations%20Are%20Not%20Complete%20Service%20Loss.md)

## Facts

| Fact | Sources | How well established |
|---|---|---|
| **RTC overlaps inference with execution.** It generates the next chunk while the current one runs, treats committed actions as fixed and inpaints the rest, with no retraining for diffusion or flow VLAs. | [RTC f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md) | Developer preprint (Physical Intelligence); NeurIPS 2025 |
| **RTC's guarantee assumes bounded delay.** An action is guaranteed only while d ≤ H − s; the next delay is estimated as the maximum of the last 10. Inference stopping altogether is not tested. | [RTC f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md) | Paper's own method statement |
| **RTC on hardware.** 480 episodes, 10 trials per task and method, 28 h of robot time; scores count completed substeps, with retries allowed on all tasks but one. With +100 and +200 ms injected, the temporal-ensembling baselines oscillated until "the robot’s protective stop is triggered". | [RTC f4–f5](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md) | Developer-run; small cells; a baseline failure, not a safety test of RTC |
| **RTC was tested only on wired LAN.** End-to-end latency 138.98 ms (mobile) and 108.76 ms (static), GPU workstation in the same building. The authors say a realistic network could "easily exceed 20ms". | [RTC f6–f7](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md) | Methods detail; authors' estimate |
| **RTC's stated limits.** Significant extra compute; diffusion and flow policies only; legged locomotion in simulation only. | [RTC f8](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md) | Authors' statement |
| **Training-time RTC fixes the delay range at training.** Delays sampled 0–10 steps, at most 200 ms on a 50 Hz robot. On a remote H100 it averaged 108 ms against 135 ms for inference-time RTC. | [TT-RTC f1, f4–f5](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Training-Time%20Action%20Conditioning%20for%20Efficient%20Real-Time%20Chunking.md) | Developer preprint; two real tasks; no trial count in text |
| **VLASH conditions on the predicted future state** (needs fine-tuning). Its 11.8× is computed: worst-case reaction latency on an H100 of 546.4 ms synchronous against 46.4 ms, 2.1× better than RTC. | [VLASH f1–f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/VLASH%20-%20Real-Time%20VLAs%20via%20Future-State-Aware%20Asynchronous%20Inference.md) | Developer preprint; derived from measured inference latency |
| **VLASH on dynamic tasks.** Ping-pong single returns 11/20 against 0/20 for each baseline; whack-a-mole 28.8 hits per round against 11.0 for RTC; Kinetix (delay 4) 81.7% against 51.2% for naive asynchronous execution. | [VLASH f3–f5](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/VLASH%20-%20Real-Time%20VLAs%20via%20Future-State-Aware%20Asynchronous%20Inference.md) | Developer-run; 20 trials per method; laptop RTX 5090 |
| **A2C2 adds a per-step correction head** to a frozen VLA's chunk, using the latest observation and the task's demonstration data: 4.7 ms per step against 101 ms for the SmolVLA base (averages). It beat RTC by 23 points only on Kinetix; on LIBERO only the naive baseline was tested. | [A2C2 f1–f3, f5](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Leave%20No%20Observation%20Behind%20-%20Real-time%20Correction%20for%20VLA%20Action%20Chunks.md) | Simulation-only preprint; internal inconsistencies (see Contradictions) |

| Fact | Sources | How well established |
|---|---|---|
| **Onboard memory is too small for the full stack.** Excluding DreamZero it needs about 50 GB; the 32 GB Jetson Orin cannot hold it; DreamZero alone needs more than 120 GB. | [Offload f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md) | Original measurement, March 2026; Microsoft report |
| **Onboard compute changes task success.** π0.5 bimanual handover: 80% (16/20) on an A100 VM or Jetson Thor, 30% (6/20) on an Orin, at chunk latencies of about 60, 144 and 440 ms. nvblox obstacle avoidance: 100% everywhere except the Orin Nano (70%). | [Offload f2–f4](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md) | 20 repetitions per task |
| **Network delay and GPU sharing cost accuracy and speed.** On a DGX Spark, π0.5 fell from 80% to 70% with added one-way latency. Time-slicing π0.5 with VLMaps raised latency 75%; unthrottled MPS, 230%. | [Offload f5, f8](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md) | Same; text and figure disagree on the latency parameters |

| Fact | Sources | How well established |
|---|---|---|
| **Independent-delay simulators understate staleness.** GPU robot simulators give each message an independent delay. Under Isaac-Net and ns-3, 4.2–4.4% of robot-steps exceeded the ns-3 95th-percentile age of information, against 1.3–1.4% with independent draws; consecutive delays correlate at 0.86–0.94. The scripted controller's return (81.8–82.9) did not change, even with an ideal link. Isaac-Net runs about a million robots at 1.24 control steps/s with the network in the loop (1.50 without) on one RTX 4090; its fidelity to OpenAirInterface and the downlink is unvalidated. | [Isaac-Net f1–f2, f4–f6](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Network-in-the-Loop%20at%20Scale%20-%20GPU-Batched%205G%20Simulation%20for%20Massively%20Parallel%20Robot%20Learning.md) | Authors' own tool; simulator-to-simulator comparison, October 2026 preprint |
| **Planning around dead zones.** A coverage-aware planner removed outage at +7.4% traversal time; the shortest-path baseline spent 7.9 s of 81.2 s disconnected. Robots were set not to halt on link loss. | [Sionna demo f2–f3](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Demo%20-%20Closed-Loop%20Sionna-Isaac%20Sim%20Co-Simulation%20Framework%20for%20Wireless-Aware%20Robot%20Navigation%20over%20ROS%202.md) | Two-page demo; one scene; no repeats |
| **Warehouse coordination assumes partial loss.** "Communication loss affects only information exchanged between different groups"; within-group state stays available. 100 simulated episodes per policy, 20–100 robots, four groups. At 20% loss: zero collisions and 3.45–7.90% control correction (Table I). | [Warehouse f1–f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Warehouse%20Robot%20Coordination%20under%20Communication%20Loss.md) | Developer preprint, September 2026; grid simulation |
| **k-connectivity planning guarantees endpoints, not links in transit.** Robots may "temporarily disconnect mid-trajectory"; 100% "of outputs" connected over 3,619 instances. In the sparse-network test 12.5% of planning cycles disconnected, against 24.7% and 27% for baselines. | [k-connectivity f1–f2, v2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Failure-Resilient%20Multi-Robot%20Coordination%20with%20k-Connectivity%20Constraints.md) | Army-funded preprint, October 2026; simulation |

### Keeping large models responsive under inference delay

- Dong and colleagues report mean success rising from 12.5/30 to 29/30 across four tasks after at most ten minutes of online data; the controlled latency-aware policy test leaves complete inference loss untested. [Reinforcement Learning for Real-Time Vision-Language-Action Policies f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Reinforcement%20Learning%20for%20Real-Time%20Vision-Language-Action%20Policies.md)

- Peng and colleagues report ten hardware trials per variant: at 1,000 ms added latency, static/dynamic success was 80%/70% for CloudEdgeVLA versus 0%/0% for VLASH. The small experiment tests added latency rather than measured fleet reliability. [Latency-Tolerant Cloud-Edge Collaborative Vision-Language-Action Models via Emergent Representational Specialization c2i-20261015-083-f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Latency-Tolerant%20Cloud-Edge%20Collaborative%20Vision-Language-Action%20Models%20via%20Emergent.md).

- Zhu and colleagues report 85% walking success in their factory scenario versus 0% with purely remote control; reported tracking errors cover successful trials only. [Enabling Remote Whole-Body Control with 5G Edge Computing c2i-20261015-101-f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Enabling%20Remote%20Whole-Body%20Control%20with%205G%20Edge%20Computing.md).

- Liang and colleagues' October 2026 cadence experiments keep actions running between observation queries; training uses 0.1-second observation intervals, with lower rates, jitter and dropout tested, rather than indefinite inference outage. [Liang 2026 f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Physical-Time%20Memory%20-%20Sparse%20Observations%20Are%20Not%20Complete%20Service%20Loss.md)

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| Black, Levine and colleagues (Physical Intelligence) | Large models need asynchronous execution for real-time control; RTC is "completely robust" to injected delay in the tested range, and training-time RTC is a "practical drop-in replacement". They think the work "does not contribute unduly" to military risks. | Developers on their own model and robots; 10 trials per cell | [RTC v1–v3](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md), [TT-RTC v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Training-Time%20Action%20Conditioning%20for%20Efficient%20Real-Time%20Chunking.md) |
| Tang et al. (VLASH; MIT, NVIDIA); Sendai et al. (A2C2; Tokyo) | Their methods are model-agnostic plug-ins that cut reaction latency without losing accuracy and extend to remote client–server VLAs; VLASH claims the first VLA ping-pong "rallies". | Developers; VLASH vendor-affiliated, A2C2 simulation only | [VLASH v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/VLASH%20-%20Real-Time%20VLAs%20via%20Future-State-Aware%20Asynchronous%20Inference.md), [A2C2 v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Leave%20No%20Observation%20Behind%20-%20Real-time%20Correction%20for%20VLA%20Action%20Chunks.md) |
| Pohland et al. (Microsoft Research) | Offloading is "not a panacea"; robots need a distributed inference platform spanning robot, edge and cloud. | Concrete measurements; recommendation matches the employer's business | [Offload v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md) |
| Sun, Xu, Malikopoulos; Hwang et al. | Learned or planned coordination improves completion under inter-group loss, and resilience under robot removal; real-communication hardware tests remain open. | Developers; simulation | [Warehouse v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Warehouse%20Robot%20Coordination%20under%20Communication%20Loss.md), [k-connectivity v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Failure-Resilient%20Multi-Robot%20Coordination%20with%20k-Connectivity%20Constraints.md) |
| Zhang et al. (Isaac-Net); Lim, Oh, Park (SUTD) | The network belongs in the training loop for fleets; study motion with site-specific radio "before a robot meets a dead zone". | Tool authors; the demo is NVIDIA-funded | [Isaac-Net v1–v2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Network-in-the-Loop%20at%20Scale%20-%20GPU-Batched%205G%20Simulation%20for%20Massively%20Parallel%20Robot%20Learning.md), [Sionna demo v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Demo%20-%20Closed-Loop%20Sionna-Isaac%20Sim%20Co-Simulation%20Framework%20for%20Wireless-Aware%20Robot%20Navigation%20over%20ROS%202.md) |

## Contradictions

- **Training-time RTC: architecture change.** The abstract claims "no modifications to the model architecture"; §IV requires one ([TT-RTC f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Training-Time%20Action%20Conditioning%20for%20Efficient%20Real-Time%20Chunking.md)).

- **A2C2: three inconsistencies** ([A2C2 f3, f4, f6](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Leave%20No%20Observation%20Behind%20-%20Real-time%20Correction%20for%20VLA%20Action%20Chunks.md)). The abstract compares both gains with RTC, but LIBERO tested only the naive baseline; Table 1 gives 64.4% against 84.2% while the text says 67% against 84%; Kinetix is 2,048 rollouts per task in one place and "10 tasks and 10 rollouts per task" in another.

- **Offload or Overload: latency parameters.** The text gives a 10 ms mean and 15 ms standard deviation; Figure 13 reads "15±10ms" ([Offload f5](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md)).

- **VLASH: rallies against single returns.** It claims "ping-pong rallies" but measured single returns ([VLASH v1, f4](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/VLASH%20-%20Real-Time%20VLAs%20via%20Future-State-Aware%20Asynchronous%20Inference.md)).

## Key numbers

| Measure | Value | Source |
|---|---|---|
| RTC injected latency; end-to-end on wired LAN | +100 and +200 ms; 138.98 ms mobile, 108.76 ms static | [RTC f5–f6](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md) |
| Training-time RTC delay range | 0–10 steps; at most 200 ms at 50 Hz | [TT-RTC f4](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Training-Time%20Action%20Conditioning%20for%20Efficient%20Real-Time%20Chunking.md) |
| VLASH worst-case reaction latency (computed, H100) | 546.4 ms against 46.4 ms (11.8×) | [VLASH f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/VLASH%20-%20Real-Time%20VLAs%20via%20Future-State-Aware%20Asynchronous%20Inference.md) |
| π0.5 handover, onboard compute | 80% (16/20) A100 VM or Thor; 30% (6/20) Orin | [Offload f3](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md) |
| π0.5, added network delay | 80% to 70% | [Offload f5](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md) |
| Age-of-information tail, independent against correlated delays | 1.3–1.4% against 4.2–4.4% of robot-steps (~3×) | [Isaac-Net f4](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Network-in-the-Loop%20at%20Scale%20-%20GPU-Batched%205G%20Simulation%20for%20Massively%20Parallel%20Robot%20Learning.md) |

## Open questions

- **Agenda (Robotics and autonomous weapons):** "What do locally autonomous robots and other physical systems do when they lose their central AI service: fail safe, or keep operating?" Open. From design documents the answer is: it depends on configuration, released work continues, and an immediate stop is not always safe. There is still no controlled test of a learned policy losing its inference service, and no exposure-adjusted incident record outside driverless vehicles.
- **What do VLA-driven robots do when remote inference stops entirely rather than slows** (buffer exhaustion, safe stop)? None of RTC, training-time RTC, VLASH or A2C2 tests it.
- **What does Digit do when Arc drops?** The agenda asks what Digit 5's independent safety controller does when its fleet link drops. Agility describes a Category 1 controlled stop but gives no Arc-loss timeout, task-completion or restart rule ([Agility FAQ v2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/FAQs%20Agility.md)).
- **Organizer follow-ups:** How far ahead do deployed VDA 5050 controllers release the base? Which comms-loss settings do deployed Spot, FORT-equipped and DJI dock fleets use? Would any of these mechanisms notice a live client relaying a faulty or hostile upstream model?

## Gaps

The evidence here is transferred from [[Robot behaviour under latency and loss of link]] and the source notes cited below. The reported controls, experiments and assessments retain their original limits; this organizing pass does not add primary-source verification.

## Sources

- [Enabling Remote Whole-Body Control with 5G Edge Computing](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Enabling%20Remote%20Whole-Body%20Control%20with%205G%20Edge%20Computing.md) · tier 2 · paper · 2020
- [FAQs | Agility](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/FAQs%20Agility.md) · tier 2 · webpage
- [Hierarchical Multi-agent Reinforcement Learning for Warehouse Robot Coordination under Communication Loss](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Warehouse%20Robot%20Coordination%20under%20Communication%20Loss.md) · tier 2 · paper · 2026
- [Latency-Tolerant Cloud-Edge Collaborative Vision-Language-Action Models via Emergent Representational Specialization](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Latency-Tolerant%20Cloud-Edge%20Collaborative%20Vision-Language-Action%20Models%20via%20Emergent.md) · tier 2 · paper · 2026
- [Physical Time as a Missing Dimension of Robot Policy Memory Dynamics](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Physical-Time%20Memory%20-%20Sparse%20Observations%20Are%20Not%20Complete%20Service%20Loss.md) · tier 2 · paper · 2026
- [Real-Time Execution of Action Chunking Flow Policies](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Real-Time%20Execution%20of%20Action%20Chunking%20Flow%20Policies.md) · tier 2 · paper · 2025
- [Reinforcement Learning for Real-Time Vision-Language-Action Policies](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Reinforcement%20Learning%20for%20Real-Time%20Vision-Language-Action%20Policies.md) · tier 2 · paper · 2026
- [Demo: Closed-Loop Sionna-Isaac Sim Co-Simulation Framework for Wireless-Aware Robot Navigation over ROS 2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Demo%20-%20Closed-Loop%20Sionna-Isaac%20Sim%20Co-Simulation%20Framework%20for%20Wireless-Aware%20Robot%20Navigation%20over%20ROS%202.md) · tier 3 · paper · 2026
- [Failure-Resilient Multi-Robot Coordination with $k$-Connectivity Constrained Submodular Maximization](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/Failure-Resilient%20Multi-Robot%20Coordination%20with%20k-Connectivity%20Constraints.md) · tier 3 · paper · 2026
- [Gemini Robotics On-Device 2 — Model Card](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Gemini%20Robotics%20On-Device%202%20-%20Model%20Card.md) · tier 3 · webpage · 2026
- [Leave No Observation Behind: Real-time Correction for VLA Action Chunks](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Leave%20No%20Observation%20Behind%20-%20Real-time%20Correction%20for%20VLA%20Action%20Chunks.md) · tier 3 · paper · 2025
- [Network-in-the-Loop at Scale: GPU-Batched 5G Simulation for Massively Parallel Robot Learning](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Network-in-the-Loop%20at%20Scale%20-%20GPU-Batched%205G%20Simulation%20for%20Massively%20Parallel%20Robot%20Learning.md) · tier 3 · paper · 2026
- [Offload or Overload: A Platform Measurement Study of Mobile Robotic Manipulation Workloads](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Offload%20or%20Overload%20-%20A%20Platform%20Measurement%20Study%20of%20Mobile%20Robotic%20Manipulation%20Workloads.md) · tier 3 · report · 2026
- [Training-Time Action Conditioning for Efficient Real-Time Chunking](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Training-Time%20Action%20Conditioning%20for%20Efficient%20Real-Time%20Chunking.md) · tier 3 · paper · 2025
- [VLASH: Real-Time VLAs via Future-State-Aware Asynchronous Inference](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/VLASH%20-%20Real-Time%20VLAs%20via%20Future-State-Aware%20Asynchronous%20Inference.md) · tier 3 · paper · 2025

---
type: source
kind: paper
title: "Network-in-the-Loop at Scale: GPU-Batched 5G Simulation for Massively Parallel Robot Learning"
author: ["Zhang, Zifan", "Han, Mingzhe", "Athreya, Kannan", "Liu, Yuchen"]
issued: 2026-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.02370"
arxiv: "2610.02370"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (http://arxiv.org/licenses/nonexclusive-distrib/1.0/)"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Real-time robot inference and network delay"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Network-in-the-Loop at Scale: GPU-Batched 5G Simulation for Massively Parallel Robot Learning

**Provenance.**
- An arXiv preprint (v1, 1 October 2026; cs.NI) introducing "Isaac-Net", a GPU 5G uplink simulator for NVIDIA Isaac Lab. Code: https://github.com/ZzZTripleZzZ/isaac-net (BSD-3-Clause); project page https://isaacnet.zifanzhang.com.
- The dot found the paper and drafted it under the editorial title "Isaac-Net - Correlated Network Delays in Robot Evaluation".
- On 2026-10-12 claude-1's importer read the whole main text and Tables I–V and checked every quote. The code was not run. No venue is listed.

**Who is behind it.** Zifan Zhang and Yuchen Liu (Computer Science, North Carolina State University) and Mingzhe Han and Kannan Athreya (Computer Science and Engineering, Ohio State University). No funding or competing-interest statement was found. The authors validate their own open-source tool. Their comparisons are against other simulators (ns-3 5G-LENA, and OpenAirInterface run with a simulated radio), not real robots on a real network.

## Facts

- The gap: "GPU robot simulators reduce the network to an independent delay per message" (Abstract). Isaac Lab's delayed actuator model "cannot express contention among teammates" (§I). ^f1
- Scale: 8,192 environments × 128 robots, about 1,048,576 robots, "runs at 1.24 control steps per second with the NR engine in the loop against 1.50 without the network" on one RTX 4090 (§IV-F). The run used a random policy, and the timing covers physics, network and observations, "not the policy forward pass or the learning update" (§IV-F). ^f2
- Fidelity against the packet-level simulator: the engine "reproduces the median delay of ns-3 5G-LENA across loads, with a median delay 5–10% low on an unseen carrier and 9% high at 32 robots per environment in closed loop" (Abstract). ^f3
- Correlated delays matter. Drawing each message's delay independently, even from the engine's own delay distribution, makes the tail too light. The share of robot-steps above the ns-3 age-of-information (AoI) 95th percentile was 4.2–4.4% under the engine and ns-3 but 1.3–1.4% under independent draws, "so its AoI tail is about three times too light in each of the five seeds in both settings" (§IV-I). Successive delays of one robot have "a correlation of 0.86–0.94 between consecutive messages" (§IV-I). These closed-loop runs used "a hand-written controller, not a learned policy" (§I). ^f4
- Outcome insensitivity: the scripted controller's task return was 81.8–82.9 for every network model, including an ideal link, so "the return of this controller does not depend on the network model in any tested setting" (§IV-I). ^f5
- Unvalidated parts:
  - Against a running OpenAirInterface stack, "no preset reproduces OAI saturation at 4.8 Mbit/s of offered load or its multi-UE tails" (§IV-D).
  - The downlink "has not yet been compared with another simulator" (§II-G).
  - In the multi-cell runs the two engines differ by about a third, "and neither is calibrated" (§IV-H).
  ^f6

## Views

- **Zhang et al.: the network belongs in training.** For robot fleets on private 5G, "the network belongs inside the massively parallel training loop" (§I), because a policy's own traffic can congest its uplink. ^v1
- **The authors: keep packet-level simulators for small-scale checks.** "packet-level simulators suit validation at small scale" (§IV-G), whereas the GPU engine is needed for training at scale. ^v2

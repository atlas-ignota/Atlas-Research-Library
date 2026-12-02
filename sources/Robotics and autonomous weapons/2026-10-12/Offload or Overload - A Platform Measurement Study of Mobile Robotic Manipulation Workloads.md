---
type: source
kind: report
title: "Offload or Overload: A Platform Measurement Study of Mobile Robotic Manipulation Workloads"
author: ["Pohland, Sara", "Foukas, Xenofon", "Ananthanarayanan, Ganesh", "Kolobov, Andrey", "Mehrotra, Sanjeev", "Radunovic, Bozidar", "Verma, Ankit", "Microsoft Research"]
issued: 2026-03
publisher: "Microsoft"
link: "https://www.microsoft.com/en-us/research/publication/offload-or-overload-a-platform-measurement-study-of-mobile-robotic-manipulation-workloads/"
report-number: "MSR-TR-2026-14"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot behaviour under latency and loss of link","Real-time robot inference and network delay"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Offload or Overload: A Platform Measurement Study of Mobile Robotic Manipulation Workloads

**Provenance.**
- A Microsoft Research technical report. The publication page gives "MSR-TR-2026-14 | March 2026" and "Published by Microsoft". PDF: https://www.microsoft.com/en-us/research/wp-content/uploads/2026/03/Robotics_offloading.pdf. No identifier for `bib` and no peer-reviewed venue.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole 15-page PDF and checked every quote.
- The dot's draft said trial counts "were not established". In fact the paper states 20 repetitions per task (^f2).

**Who is behind it.**
- Sara Pohland (UC Berkeley) and six Microsoft authors; the page lists Microsoft Research Lab – Cambridge and the "Future AI Infrastructure" group. No funding or competing-interest statement.
- Microsoft sells the cloud and edge compute that offloading would use, and the report ends by calling for a distributed inference platform. Read its offloading conclusions as coming from an interested party. The measurements themselves are concrete and described in detail.

## Facts

- Memory: excluding DreamZero, the full workload stack "plus the OS, requires a minimum of approximately 50GB of memory" (§5.1, p. 6). The 32 GB Jetson Orin and 8 GB Orin Nano cannot hold it. DreamZero alone needs more than 120 GB. As of March 2026, original measurements. ^f1
- Trial count: "We repeat each task described in Table 2 twenty times to report our results (Figures 5–8)" (§5.2, p. 6). ^f2
- Onboard compute changes task success. For a bimanual handover with π0.5 on SO-101 arms, "the task accuracy (Figure 8b) on the A100 VM and the Thor is 80%, while it drops to 30% on the Orin" (§5.2.4, p. 7). Given 20 repetitions (^f2), that is 16/20 against 6/20. The authors attribute the drop to action-chunk latency (about 60 ms, 144 ms and 440 ms). ^f3
- Navigation safety: nvblox obstacle avoidance success "is 100% on all platforms except the Nano", where it fell to 70% (§5.2.3, p. 7). ^f4
- Network latency cost: π0.5 accuracy "is 80% on the DGX Spark when the network connectivity is ideal, it drops to 70% once we introduce additional network latency (normal distribution with 10ms mean and 15ms standard deviation one-way [22])" (§6.1, p. 9). The Figure 13 legend instead reads "15±10ms", so the mean and standard deviation are swapped between text and figure. ^f5
- Battery figures are estimates. The authors "estimate the increase in battery lifetime for the Stretch 3 robot if all computations were offloaded", assuming a 216 Wh battery, a 30 W baseline and a Raspberry Pi 5 drawing about 6 W (§5.3, p. 8). No endurance trial was run. ^f6
- DreamZero was not run on a robot: "we use it in simulation, using video feeds of a robot tasked with grabbing a frying pan from the hob" (§4.3.2, p. 5). Its inference took 6.22 s on an A100 and 19.27 s on a Jetson Thor (§5.2.5). ^f7
- Sharing a GPU between π0.5 and VLMaps by time-slicing or unthrottled MPS "results in an inference latency increase of 75% and 230%, respectively" (§7.2.1, p. 12). ^f8

## Views

- **Pohland et al. (Microsoft Research): offloading helps but is hard.** "offloading is not a panacea and requires straddling a complex tradeoff of GPUs, connectivity, and video compression" (§1). They conclude that robots need "a distributed robotics inference platform that spans robots, edge, and cloud resources" with QoS-aware scheduling (§8). The basis is the measurements in §§5–7. The recommendation aligns with the authors' employer's business. ^v1

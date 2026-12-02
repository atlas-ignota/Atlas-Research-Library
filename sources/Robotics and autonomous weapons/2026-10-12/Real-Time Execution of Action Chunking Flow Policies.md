---
type: source
kind: paper
title: "Real-Time Execution of Action Chunking Flow Policies"
author: ["Black, Kevin", "Galliker, Manuel Y.", "Levine, Sergey"]
issued: 2025-06-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.07339"
arxiv: "2506.07339"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Real-time robot inference and network delay"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Real-Time Execution of Action Chunking Flow Policies

**Provenance.**
- An arXiv preprint: v1 was posted on 9 June 2025 and v2 on 5 December 2025. The v2 PDF carries the line "39th Conference on Neural Information Processing Systems (NeurIPS 2025)", and the arXiv comment reads "published in NeurIPS 2025". The proceedings version was not compared. The dot dated the note from v2; `issued` follows `bib` (v1).
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF with `fetch-source`: main text, NeurIPS checklist and appendices A.1–A.7. All five of the dot's quoted facts held, including the latency and episode counts.
- Lowered from tier 1 to 2. It is evidence about bounded inference delay, not about losing inference altogether. No `full-text` is wanted.

**Who is behind it.**
- All three authors are at Physical Intelligence; Black and Levine are also at UC Berkeley.
- The real-robot experiments use the company's own π0.5 model on its own robots, run by its own operators. This is a developer evaluating a method on its own system.
- No funding or competing-interest statement was seen. The acknowledgements thank Physical Intelligence staff and "the whole team of robot operators at Physical Intelligence".
- Simulation code is released. The NeurIPS checklist says the π0.5 training data "as well as the real robot runtime code, are not released as these are proprietary". Outsiders therefore cannot replicate the hardware results.

## Facts

- **Method.** RTC generates the next action chunk while the robot executes the current one. It conditions on the actions already committed, using inference-time inpainting with soft masking. The authors say it is "applicable to any diffusion- or flow-based VLA out of the box with no re-training" (Abstract). ^f1
- **Built-in assumption.** RTC guarantees an action is available only while the inference delay d stays within the unexecuted part of the chunk (d ≤ H − s). Under that condition "this strategy will satisfy the real-time constraint" (§2). Algorithm 1 sets the expected delay to the maximum of a buffer of recent delays, a step labelled "Estimate the next inference delay conservatively" (§3.3). The real-world buffer size is b = 10 (Table 4). The paper does not test what happens when inference stops altogether. ^f2
- **Simulation.** The benchmark has 12 dynamic Kinetix tasks with force-based control and added action noise. The authors "report binary success rates with 2048 rollouts per data point" (§4.1). ^f3
- **Hardware scale and scoring.** "We evaluate each task and method for 10 trials for a total of 480 episodes, adding up to 28 hours of pure robot execution time" (§4.2). "Each episode gets an integer score corresponding to how many substeps of the task it completed successfully". "All tasks, except for light candle, allow for retrying until the time limit" (§4.2). ^f4
- **Injected latency.** Base latency is 76 ms of model time for the baselines and 97 ms for RTC, plus 10–20 ms of LAN. The authors "also evaluate all methods with +100ms and +200ms of injected latency" (§4.2). At those delays neither temporal-ensembling baseline could run, the oscillations being so severe that "the robot’s protective stop is triggered" (Figure 6 caption). ^f5
- **Network conditions.** The end-to-end total is 138.98 ms on the mobile robot and 108.76 ms on the static rig (Appendix A.3, Table 2). Both robot computers and the GPU workstation are "connected to the same LAN via a wired Ethernet connection" (Table 2 caption). Inference ran "in a workstation in the same building as the robots" (A.7). No Wi-Fi, wide-area or cloud link was tested; longer delays were simulated by injection. ^f6
- **Remote inference is the motivating case.** The authors note that π0 reports 13 ms of network latency under ideal wired conditions, and that "In a more realistic setting, the network overhead alone could easily exceed 20ms" (§2). ^f7
- **Stated limits.** RTC "adds significant computational overhead compared to methods that sample directly from the base policy, and it is applicable only to diffusion- and flow-based policies". Legged locomotion "is represented in our simulated benchmark but not our real-world results" (§6). ^f8

## Views

- **Black, Galliker and Levine: large models will need asynchronous execution.** "applying large models to real-time control problems effectively will require some form of asynchronicity" (§1). Their reasoning is that big VLAs are slow and need hardware that is hard to put on mobile robots, which adds remote-inference overhead (§1). ^v1
- **The authors: RTC is robust to delay within the tested range.** "RTC is completely robust to injected delay, showing no degradation" in throughput, while synchronous inference degrades linearly (§4.2). They also say RTC completes tasks faster than synchronous inference even with the pauses removed, which they read as fewer mistakes (§4.2). This is the developers' claim from 10 trials per cell. ^v2
- **The authors on misuse.** In the NeurIPS checklist they acknowledge possible military applications, but "the authors believe that this work does not contribute unduly to these risks" (checklist Q9; also Appendix A.1). ^v3

## Summary

Large vision-language-action models (VLAs) take tens to hundreds of milliseconds to produce a chunk of future actions, while robots need commands every 20 ms. The common workaround is synchronous chunking: run inference, then execute the chunk. It pauses between chunks, and switching naively to a new chunk causes jerks. Real-time chunking (RTC) starts the next inference while the current chunk is still running. It treats the actions that will run during the delay as fixed, and "inpaints" the rest of the new chunk to be consistent with them. This uses guidance during flow-matching denoising, at the cost of extra compute.

In a dynamic simulated benchmark, RTC beat naive asynchronous switching, temporal ensembling and bidirectional decoding as delay grew. On six real bimanual tasks with π0.5 (480 episodes), it matched or beat synchronous inference on throughput and showed no loss when 100 or 200 ms of latency was injected. Temporal ensembling triggered the robots' protective stop at those delays.

This is the main reference for how current VLA robots tolerate inference delay, including delay from remote inference. It shows that a buffer of committed actions can cover delays up to a fraction of the chunk (the authors cite delays above 300 ms in the match-lighting task). It does not show safe behaviour once the buffer runs out or the link is lost. All network tests ran on wired LAN in one building, and longer delays were injected artificially.

## Key numbers

- Kinetix benchmark: 12 tasks, 2048 rollouts per data point, delays from 0 to 4 steps with H = 8 (§4.1).
- Real world: 6 tasks, 10 trials per task and method, 480 episodes, 28 hours of robot time (§4.2).
- π0.5 setup: H = 50, a 20 ms control period, 5 denoising steps. Model latency is 76 ms for the baselines and 97 ms for RTC; LAN adds 10–20 ms (§4.2; Appendix A.3, Table 3).
- Injected latency of +100 ms and +200 ms, corresponding to d ≈ 11 and d ≈ 16 (§4.2).
- End-to-end latency: 138.98 ± 6.71 ms mobile and 108.76 ± 2.34 ms non-mobile, over wired Ethernet (Appendix A.3, Table 2).
- The Figure 1 caption reports match lighting with "inference delays in excess of 300 milliseconds", and the same motion 20% faster than synchronous inference.

## Methods and limits

- **Developer-run.** One company evaluated the method on its own model, robots and operators, and the real-robot runtime code is proprietary.
- **Small hardware sample.** 10 trials per cell. Scores count completed substeps with retries allowed, so they are not whole-task success rates; light candle is the only task without retries.
- **Bounded delay only.** Delays were bounded and injected on a wired LAN. There was no wireless or cloud link, no delay spike beyond the delay buffer, and no outage. Behaviour after the committed actions run out is not studied.
- **Protective stop is anecdotal.** The protective-stop observation is a reported failure of the baselines, not a safety evaluation of RTC.
- **No independent replication** was checked. See [[Training-Time Action Conditioning for Efficient Real-Time Chunking]] for the same group's follow-up. [[Leave No Observation Behind - Real-time Correction for VLA Action Chunks]] and [[VLASH - Real-Time VLAs via Future-State-Aware Asynchronous Inference]] compare against RTC.

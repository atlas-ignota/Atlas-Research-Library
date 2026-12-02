---
type: source
kind: paper
title: "VLASH: Real-Time VLAs via Future-State-Aware Asynchronous Inference"
author: ["Tang, Jiaming", "Sun, Yufei", "Zhao, Yilong", "Yang, Shang", "Lin, Yujun", "Zhang, Zhuoyang", "Hou, James", "Lu, Yao", "Liu, Zhijian", "Han, Song"]
issued: 2025-11-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.01031"
arxiv: "2512.01031"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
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

# VLASH: Real-Time VLAs via Future-State-Aware Asynchronous Inference

**Provenance.**
- An arXiv preprint: v1 was posted on 30 November 2025 and v2 on 26 July 2026. The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the whole v2 PDF with `fetch-source`, including Appendices I–III. All four of the dot's quoted facts held. Symbols in some tables and captions did not survive text extraction, so values were taken from the tables and the running text.
- `issued` follows `bib` (v1); the dot had used the v2 date.
- Lowered from tier 2 to 3: a method preprint with limited hardware trials.

**Who is behind it.**
- The authors are from MIT, NVIDIA, Tsinghua University, UC Berkeley, UCSD and Caltech. Four of the ten, including the last author Song Han, list NVIDIA, a GPU vendor, as an affiliation; all latency results are on NVIDIA GPUs.
- No funding or competing-interest statement was seen. Code is released on GitHub (mit-han-lab/vlash).
- The authors evaluate their own method against baselines they ran themselves.

## Facts

- **Method.** VLASH conditions the policy on the robot state predicted for when the new actions will start. That state is computed by rolling the current state forward through the actions still to be executed. This needs fine-tuning, because "simply feeding a future robot state at test time is insufficient to achieve accurate and stable asynchronous control" (§IV-B). For π0.5 on real robots, the authors also "apply a projection layer to map the robot state into an embedding, bypassing the tokenizer" (§V-B). Appendix III calls this addition optional. ^f1
- **The 11.8× figure is computed, not measured end to end.** The maximum reaction latency is defined as "the worst-case delay from an environmental change to the first executed action informed by an observation of that change" (§V-B2). It is derived from measured inference latency and a synchronous baseline that executes a 25-step chunk at 50 Hz, "approximately 0.5 seconds per action chunk" (§V-B2). On an H100 this gives 546.4 ms synchronous against 46.4 ms for VLASH, which is 11.8× (Table II). Against RTC the speedup is 2.1×. ^f2
- **Hardware scoring.** "For each task, we conduct 20 rollouts per method. Each rollout allows up to 3 attempts", and success is "the number of successes divided by the total number of attempts across all rollouts" (§V-B1). The tasks are pick and place, stacking and sorting, run on a laptop RTX 5090 at an inference delay of 2 steps. ^f3
- **Dynamic tasks.** Ping-pong is scored as "the single-return hit rate over 20 trials, where each trial consists of one serve from the human" (§V-B2). VLASH scored 11/20 (55%), and synchronous, naive asynchronous and RTC each scored 0/20 (Table III). Whack-a-mole averaged 28.8 hits per round over 5 rounds, against 11.0 for RTC and 3.2 for synchronous (Table III). Action quantization of 2 was used for all methods. ^f4
- **Simulation.** On Kinetix, "at inference delay of 4 steps, VLASH achieves 81.7% success rate compared to only 51.2% for Naive Async", with "1,024 rollouts per data point" (§V-A1). On LIBERO the authors compared only against synchronous inference, because "different asynchronous methods behave similarly" there (§V-A2). ^f5

## Views

- **Tang et al.: model-agnostic real-time control.** "VLASH is model-agnostic and enables state-of-the-art VLAs to achieve low reaction latency without sacrificing capability or accuracy" (§II). The authors add: "To the best of our knowledge, we are the first to demonstrate a VLA successfully playing ping-pong rallies with a human" (§V-B2). The measured metric, however, is single returns. ^v1

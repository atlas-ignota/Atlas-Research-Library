---
type: source
kind: paper
title: "Training-Time Action Conditioning for Efficient Real-Time Chunking"
author: ["Black, Kevin", "Ren, Allen Z.", "Equi, Michael", "Levine, Sergey"]
issued: 2025-12-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.05964"
arxiv: "2512.05964"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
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

# Training-Time Action Conditioning for Efficient Real-Time Chunking

**Provenance.**
- A short arXiv preprint (v1 posted 5 December 2025, v2 on 9 December 2025). No venue is stated. The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the whole v2 PDF with `fetch-source`. All five of the dot's quotes held.
- `issued` follows `bib` (v1); the dot had used the v2 date.
- Lowered from tier 2 to 3: a brief follow-up to [[Real-Time Execution of Action Chunking Flow Policies]], with real-robot results shown only in charts.

**Who is behind it.**
- All four authors are at Physical Intelligence, the group behind the original real-time chunking (RTC) method.
- They evaluate the method on the company's π0.6 model, using tasks from its π0*.6 work.
- No funding or competing-interest statement was seen. The acknowledgements thank the company's robot operators.

## Facts

- **Method.** The model is trained with a simulated inference delay. It is conditioned on a ground-truth action prefix and learns to generate only the rest of the chunk, which removes RTC's inference-time inpainting cost (§IV). ^f1
- **Architecture change.** The abstract claims "no modifications to the model architecture or robot runtime". §IV, however, lists as its first required change: "Modify the model architecture to allow for a different flow matching timestep for each action timestep". The authors add that "This does not change the number of learnable parameters." ^f2
- **Simulation.** All methods were compared at equal training compute: "We do this so that all methods are matched in training compute" (§V-A). The training-time version wins at larger delays, "with the gap significantly widening as the delay increases". It "performs very marginally worse at delays of 1 and 0" (§V-A). ^f3
- **Real robot.** Each checkpoint was fine-tuned "for 8,000 gradient steps with a batch size of 512". Delays were sampled "uniformly between 0 and 10 during training, which supports a maximum latency of 200ms on a 50Hz robot" (§V-B). Inference ran on a remote H100 server, "averaging 108ms of end-to-end latency for training-time RTC (d ≈ 5) and 135ms for inference-time RTC (d ≈ 7)" (§V-B). The two tasks were box building and espresso making. The text gives no trial count, and success rates and durations appear only in Figure 5. ^f4
- **Authors' limits.** The method "is fundamentally less flexible than inference-time RTC". It "requires carefully choosing the distribution of delays to simulate at training time based on the expected inference latency" (§VI). ^f5

## Views

- **Black, Ren, Equi and Levine: a drop-in replacement.** The authors claim that "training-time RTC maintains both task performance and speed parity with inference-time RTC while being computationally cheaper" (Abstract). They call it "a practical drop-in replacement for inference-time inpainting in real-time robot control" (Abstract). Support is Kinetix simulation plus two real tasks, run by the developers. ^v1

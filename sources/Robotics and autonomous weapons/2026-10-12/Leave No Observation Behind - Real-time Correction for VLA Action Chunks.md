---
type: source
kind: paper
title: "Leave No Observation Behind: Real-time Correction for VLA Action Chunks"
author: ["Sendai, Kohei", "Alvarez, Maxime", "Matsushima, Tatsuya", "Matsuo, Yutaka", "Iwasawa, Yusuke"]
issued: 2025-09-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.23224"
arxiv: "2509.23224"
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

# Leave No Observation Behind: Real-time Correction for VLA Action Chunks (A2C2)

**Provenance.**
- An arXiv preprint (v1 only, 27 September 2025); no venue is stated. The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the whole v1 PDF with `fetch-source`: main text, appendices A.1–A.6 and Tables 1–8. All four of the dot's quoted facts held.
- Lowered from tier 2 to 3: a simulation-only method preprint.

**Who is behind it.**
- The five authors are at the University of Tokyo.
- The paper has no funding, acknowledgements or competing-interest statement. Its ethics statement says "All experiments were conducted on publicly available datasets."
- The authors evaluate their own method and release code for both experiments. They state: "We used Large Language Models to polish our writing" (A.6).

## Facts

- **Method.** A2C2 is a small correction head, run every control step, that adds a residual to each action of a frozen VLA's chunk using the latest observation. "The correction head is trained on the same dataset as the base policy" (§7). Its targets are actions "originally collected from expert demonstrations" (§3.2). The base policy is not retrained, but the head needs task data. ^f1
- **Simulation only.** "We use the two simulation environments, Kinetix and LIBERO Spatial, for the experiments" (§4.1). There are no physical-robot results. ^f2
- **Which result compares with RTC.** The abstract reports gains of "+23% point and +7% point respectively, compared to RTC" for Kinetix and LIBERO Spatial. The introduction attributes both figures to Kinetix: 23 points over RTC with delay, and 7 points over RTC at long execution horizons (§1). On LIBERO Spatial only naive asynchronous execution and A2C2 were tested (§5.2). The LIBERO gains are therefore over the naive baseline, not over RTC. ^f3
- **LIBERO numbers.** Table 1 reports 64.4% for naive execution and 84.2% for A2C2 at execution horizon 40 and delay 10, with "50 rollouts per task". The §5.2 text gives 67% versus 84% for the same setting. Those figures match the earlier 10-rollout run in Table 7. ^f4
- **Speed.** On an "NVIDIA RTX 5080 laptop GPU (16GB VRAM)", averaged "over 100 trials each", the correction head took "4.7 msec" per step against 101 ms for the 450M-parameter SmolVLA base (Appendix A.5, Table 8). These are averages, not worst-case timings. ^f5
- **Reporting inconsistency.** Appendix A.1.3 says "In the evaluation, we rolled out 2048 per task" for Kinetix's 12 tasks. The caption of the Kinetix results table (Table 4) says "10 tasks and 10 rollouts per task". ^f6

## Views

- **Sendai et al.: a plug-in for real-time control.** "These results indicate that A2C2 is an effective, plug-in mechanism for deploying high-capacity chunking policies in real-time control" (Abstract). The authors argue the approach "naturally extends to client–server architectures where large VLAs are executed remotely" (§7). They concede that "further work is needed to validate its scalability to richer language instructions, out-of-distribution settings, and more dynamic tasks beyond those in LIBERO Spatial" (§7). ^v1

---
type: source
kind: paper
title: "MotorMind: Scaffolding General Vision Language Models for Zero-Shot Robot Manipulation"
author: ["Li, Bingxuan", "Song, Siqi", "Wu, Yizhuo", "Yao, Jiarui", "Zhang, Tong", "Zhang, Huan"]
issued: 2026-09-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.38078"
arxiv: "2609.38078"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot capabilities and production outlook"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# MotorMind: Scaffolding General Vision Language Models for Zero-Shot Robot Manipulation

**Provenance.**
- An arXiv preprint, v1 posted 29 September 2026; no venue is stated. The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the whole v1 PDF with `fetch-source`, including Appendices A–G. The importer also read the arXiv HTML version to recover the real-robot table and the backbone-figure caption, which the PDF extraction had garbled.
- Figure and table numbers below follow the PDF; the HTML numbers some of them differently.
- All four of the dot's quoted facts held, and so did its two noted inconsistencies.
- The paper's role prompts tell the model how to behave. They are reproduced in the paper as data and were treated as such here.

**Who is behind it.**
- Six authors at the University of Illinois Urbana-Champaign; the first three contributed equally.
- No funding, acknowledgements or competing-interest statement was seen.
- The authors evaluate their own harness against baselines they configured themselves.
- The system depends on general-purpose models: Qwen3.8-Flash-Next, with GPT-6 Sol via API as a stronger backbone. One baseline (CaP-X) used GPT-5.6-terra and Claude Opus 5.
- The diagnostic benchmark was built with OpenAI's Codex agent and then reviewed by a human expert (Appendix B.1–B.2).

## Facts

- **Harness.** One frozen vision-language model (VLM) plays five roles: planner, executor, monitor, verifier and memory. It proposes mid-level moves (translate, rotate, gripper). A deterministic controller validates them and turns them into robot motion (§3). The system "uses no LIBERO demonstrations, task-specific policy fine-tuning, or learned task-specific action model" (§4.1). ^f1
- **Simulation results.** MotorMind "achieves 66.7% success on the base LIBERO-PRO suites and 53.8% under perturbations, compared with at most 13.3% and 19.2%, respectively, for the prior zero-shot methods we evaluate" (Abstract; Table 3). Mean episode times are 223.4 s and 248.5 s. Fine-tuned VLA policies average 98.3% (π0.5, OpenVLA-OFT) to 100% (MolmoAct2) on the base tasks, in about 6 s per episode (Table 3). Under perturbation the fine-tuned π0.5 reaches 63.3%. The authors highlight that "across 240 perturbed episodes, MotorMind achieves 53.8% average success, compared with 51.2% for OpenVLA-OFT" (§4.1). ^f2
- **Real robot.** On an xArm6, each object–destination pair was "evaluated over 10 trials per setting", across 3 objects, 2 destinations and 2 settings (§5; Table 5). The result was a "pooled success rate of 95% across Direct Perception (98%) and Human Perturbations (92%)". Four semantic tasks, at 5 trials each, scored "80%, 100%, 100%, and 60%" (§5). ^f3
- **Interruption is not immediate.** When the monitor raises a STOP alert, "The Controller reaches the next action boundary before stopping, and pending commands are discarded" (§3.4). "The Monitor does not choose corrective motions" (§3.4). ^f4
- **A scoring gap.** For the stove task in the prompt-shift suite, the check "does not independently verify the requested intermediate table placement or that the stove remains on at termination" (Appendix E.2). ^f5
- **Inconsistent evaluation description.** Appendix D.1 says "We evaluate three LIBERO task families: Spatial, Object, and Goal", but then computes "4 task families × 5 conditions × 10 tasks, yielding 200 task configurations". Appendix D.2 states "All evaluated VLA weights remain frozen; we perform no additional policy training or fine-tuning" and "we use the same OpenPI libero_base checkpoint". Table 3 nevertheless reports separate fine-tuned and zero-shot π0.5 rows. ^f6
- **Backbone swap.** Replacing the backbone with GPT-6 Sol raised the average across the three base suites to 83.3%, with longer wall times "most notably on Spatial (370.4 s versus 199.0 s)" (§6). The figure caption says this comparison was run "on single seed" (backbone-sensitivity figure, Figure 6 in the PDF). Its per-suite baseline scores (Spatial 70%, Object 80%, Goal 50%) differ from Table 3 (75%, 80%, 45%). ^f7
- **Where it fails.** "Grounding errors account for the largest share overall" (§6). Appendix G's figure separately counts "False done: the model declared the task complete while its goal predicate was false". In the diagnostic, action selection was "the least accurate capability for every evaluated model, ranging from 18.75% to 60.00%" (§2). ^f8
- **Dynamic tasks are slow and stress-test only.** The conveyor moves at "1.5 mm/s" (Appendix E.1). The authors say the adaptive suite should "be framed as stress tests rather than precise quantitative evidence" (Appendix E; their wording is "This study be framed as stress tests rather than precise quantitative evidence"). ^f9

## Views

- **Li, Song, Wu et al.: general VLMs can already drive robots.** "These results show that a general-purpose VLM, when equipped with an appropriate mid-level action representation and asynchronous execution harness, can perform effective zero-shot robotic manipulation" (Abstract). ^v1
- **The authors: better VLMs will fix the remaining errors.** They read the failure analysis as suggesting "that these bottlenecks can increasingly be addressed by stronger future VLMs with improved visual understanding and self-verification" (§7). The evidence is one backbone swap, run on a single seed. ^v2

## Summary

MotorMind asks whether a general-purpose VLM, with no robot training, can operate a robot arm the way a human teleoperator would: look, issue a small move, check the result, and correct. The harness gives one frozen VLM five roles. It plans subgoals, proposes short batches of moves ("move left 12 mm", "close gripper"), monitors execution in the background, verifies outcomes, and keeps a memory note. A deterministic controller executes the moves and reports what the robot actually did.

On the LIBERO-PRO simulation benchmark, MotorMind solved two-thirds of base tasks and about half of perturbed ones. Zero-shot VLA policies and the coding-agent baseline managed at most about one-fifth. Policies fine-tuned on LIBERO still did far better on base tasks, and took about 6 s per episode against MotorMind's roughly 220 s. Under perturbation, MotorMind was close to fine-tuned OpenVLA-OFT. On a real xArm6 it placed three objects in two containers in 95% of 120 trials, including trials where a person moved things mid-task. A stronger backbone (GPT-6 Sol) raised simulated success to 83%, but more slowly.

This bears on capability trajectory. Frontier general models are starting to control robots directly, without robot-specific training, and their gains may carry straight into robotics. The safety evidence is narrow. Stops take effect only at the next action boundary. The physical tests are simple tabletop placements. The dynamic tasks are slow stress tests, and the method description has internal inconsistencies.

## Key numbers

- LIBERO-PRO: 66.7% base and 53.8% perturbed success; mean times 223.4 s and 248.5 s (Table 3).
- Best prior zero-shot method: 13.3% base and 19.2% perturbed (Abstract; Table 3).
- Fine-tuned VLAs on base tasks: 98.3–100%, in about 6 s per episode (Table 3).
- Real robot: 95% pooled over 3 objects × 2 destinations × 2 settings × 10 trials (Direct Perception 98%, Human Perturbation 92%); semantic tasks 80/100/100/60% at 5 trials each (§5; Table 5).
- Ablations: no replanning 36.7%, no verifier 60.0%, no planner 0.0% (§6).
- GPT-6 Sol backbone: 83.3% average on base suites, single seed (§6; Figure 6).
- Diagnostic latency per query: 0.276 s for Qwen3.8-Flash-Next and 8.724 s for GPT-6 Astra (§2).

## Methods and limits

- **Self-evaluation.** The authors run their own harness against baselines they configured. No independent replication.
- **Inconsistent documentation.** The task-family count (three versus four) and the fine-tuned versus frozen π0.5 baseline are described inconsistently (Appendix D).
- **Thin backbone evidence.** The backbone comparison uses one seed, and its per-suite baseline differs from Table 3.
- **Narrow real-robot tests.** Real-robot evidence is tabletop pick-and-place with three objects. It says nothing about reliability in open settings.
- **Stops are not immediate.** STOP takes effect at the next action boundary, and no physical-harm or near-miss measures are reported.
- **Gentle dynamic tests.** The dynamic tests use a 1.5 mm/s conveyor in simulation; the authors call them stress tests.

---
type: source
kind: paper
title: "Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models"
author: ["Shi, Lucy Xiaoyang", "Ichter, Brian", "Equi, Michael", "Ke, Liyiming", "Pertsch, Karl", "Vuong, Quan", "Tanner, James", "Walling, Anna", "Wang, Haohuan", "Fusai, Niccolo", "Li-Bell, Adrian", "Driess, Danny", "Groom, Lachy", "Levine, Sergey", "Finn, Chelsea"]
issued: 2025-02-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.19417"
arxiv: "2502.19417"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot capabilities and production outlook"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models

**Provenance.**
- An arXiv preprint (v1 posted 26 February 2025, v2 on 15 July 2025). The v2 PDF is formatted for the Proceedings of the 42nd International Conference on Machine Learning (ICML 2025, PMLR 267), and the arXiv comment reads "ICML 2025". The PMLR version itself was not compared.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF with `fetch-source`, including Appendices A–C. All four of the dot's quoted facts held.
- `issued` follows `bib` (v1); the dot had used the v2 date.
- Quantitative results appear only as bar charts, whose values did not survive text extraction. Only numbers stated in the text are given here.

**Who is behind it.**
- All fifteen authors are at Physical Intelligence. Shi, Pertsch and Finn are also at Stanford, and Pertsch and Levine at UC Berkeley. Correspondence is to the company.
- The system is built on the company's own π0 model and evaluated on its own robots by its own operators: a developer grading its own system.
- No funding or competing-interest statement was seen. The acknowledgements thank "the entire team of robot operators at Physical Intelligence for their immense contributions to data collection, annotation, and policy evaluations".
- The impact statement says only that there are "many potential societal consequences of our work, none of which we feel must be specifically highlighted here."

## Facts

- **Design.** A fine-tuned vision-language model (VLM) acts as the high-level policy. It turns open-ended prompts and spoken corrections into short commands such as "pick up one piece of lettuce" for the low-level π0 VLA. Both are built from PaliGemma-3B (§4.4). Training data for the high level is synthetic: a large VLM imagines user prompts and interjections for segmented teleoperation data (§4.3). ^f1
- **Correction cadence.** High-level inference reruns "either when one second has elapsed, or when a new interaction with the user takes place" (§4.1). "When the system receives a user intervention, the high-level inference is triggered immediately" (§4.2). ^f2
- **Evaluation protocol.** Scores are "measured by a human evaluator who is blind to the method being run. Each evaluation consists of 20 trials per task per method" (§5.2). Instruction accuracy scores each high-level command. "For flat baselines, which lack interpretable language predictions, scoring is based on the evaluator’s interpretation of the intent of the policy behavior". Task progress is "computed by the proportion of objects that are successfully placed in their correct locations or configurations" (§5.2). Neither metric is whole-task success. ^f3
- **Headline comparison.** "Hi Robot averages over 40% higher instruction accuracy than GPT-4o" (Figure 5 caption), with GPT-4o used as the high-level model over the same low-level policy. With an expert human issuing the high-level commands, the low-level policy "executes nearly flawlessly, showing that failures stem more from reasoning than actuation" (§5.3). ^f4
- **Baseline handicap.** The GPT-4o baseline's system prompt reads "Every 2 seconds, you can issue one instruction from a provided list" (Appendix C.5). Hi Robot replans every second. The authors "carefully engineer the prompt" for GPT-4o, but it is not fine-tuned on their data (§5.1). ^f5
- **Latency.** On an RTX 4090, the low-level policy takes 73 ms per step on board and 86 ms in the "Total (off-board + WiFi)" configuration. A high-level decoding step takes 47 ms prefill plus 13.2 ms decode (Appendix B.3). The system uses "one to two NVIDIA GeForce RTX 4090 consumer-grade GPUs" (Appendix B.2). ^f6
- **Failure modes the authors report.** At the high level, long-context instructions fail "since the current system lacks memory". At the low level, the system can be "grabbing cheese when the robot is close to it despite user’s lactose intolerance", which the authors attribute to training bias toward nearby objects. Other low-level failures are error accumulation and failure to recover after out-of-distribution events such as dropped objects (Appendix C.4). ^f7

## Views

- **Shi et al.: hierarchy plus synthetic data enables steerable robots.** The authors conclude that Hi Robot "surpasses multiple prior approaches, including using API-based VLMs and flat VLA policies, in both alignment with human intent and task success" (§1). Their ablations credit both the synthetic data and the hierarchical split (§5.4). ^v1
- **The authors on their own limits.** Training the high level "relies in some amount of prompt engineering to produce synthetic training examples". "The training process decouples the high-level and low-level models", so neither knows the other's capabilities except through the training examples (§6). ^v2

## Summary

Hi Robot splits a robot policy in two. A VLM reads the user's open-ended request ("make me a vegetarian sandwich", "that's not trash") and the camera images, and emits a simple next command and an optional spoken reply. A π0 VLA then executes that command. Because real interaction data are scarce, the high-level model is trained on synthetic prompts that a large VLM invents to fit segments of teleoperated demonstrations.

The team tested three domains on three robot types: table bussing (single arm), sandwich making (two arms) and grocery shopping (mobile two-arm). A blinded evaluator ran 20 trials per task per method. Hi Robot beat a flat π0 policy and a GPT-4o high-level planner on instruction accuracy and task progress. With a human expert giving the commands, the low level performed almost perfectly. The authors therefore locate most failures in reasoning, not actuation.

The paper is evidence that language corrections can steer a learned robot policy mid-task. It is weak evidence on safety-critical intervention. Corrections are picked up within about a second, but there is no measured time from a "stop" to physical compliance. The scores are partial-credit measures. The authors' own failure list shows a user's stated constraint being violated physically when an object is close by. All results come from the developer's lab, and the numbers are in charts only.

## Key numbers

- 3 task domains, 3 robot platforms (UR5e, bimanual ARX, mobile ARX), 20 trials per task per method, scored by a blinded human evaluator (§5.1–5.2; Appendix B.4).
- High-level replanning every 1 s or on user input; the GPT-4o baseline issues one command every 2 s (§4.1; Appendix C.5).
- Instruction accuracy more than 40% higher than GPT-4o on average (Figure 5 caption).
- Low-level step: 73 ms on board, 86 ms off board over Wi-Fi, on an RTX 4090 (Appendix B.3).
- High-level training takes about 2 hours on 8 H100 GPUs (Appendix C.3).

## Methods and limits

- **Developer-run.** Developer-run on the company's own models and robots. No independent replication was checked.
- **Partial-credit metrics.** The metrics are partial credit. Flat baselines' instruction accuracy is inferred from behaviour by the evaluator, which is a measurement asymmetry against the flat policy.
- **Uneven comparisons.** Baseline conditions are not identical: GPT-4o chooses from a fixed command list at half Hi Robot's replanning rate.
- **Task-specific high-level policies.** A separate high-level policy is trained for each task (Appendix A.2), and it has no memory (Appendix C.4).
- **No outage or adversarial tests.** Latency was measured on local hardware only, with no network-loss or outage tests. There was no adversarial or unsafe-instruction testing; compare [[RoboHarm - Do Frontier Robot Policies Refuse Unsafe Instructions]].
- **Charts only.** Per-task numbers appear only in charts.

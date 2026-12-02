---
type: source
kind: paper
title: "MEM: Multi-Scale Embodied Memory for Vision Language Action Models"
author: ["Torne, Marcel", "Pertsch, Karl", "Walke, Homer", "Vedder, Kyle", "Nair, Suraj", "Ichter, Brian", "Ren, Allen Z.", "Wang, Haohuan", "Tang, Jiaming", "Stachowicz, Kyle", "Dhabalia, Karan", "Equi, Michael", "Vuong, Quan", "Springenberg, Jost Tobias", "Levine, Sergey", "Finn, Chelsea", "Driess, Danny"]
issued: 2026-03-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.03596"
arxiv: "2603.03596"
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

# MEM: Multi-Scale Embodied Memory for Vision Language Action Models

**Provenance.**
- An arXiv preprint (v1 posted 4 March 2026, v2 on 8 March 2026), with a project page at pi.website/research/memory. No venue is stated.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF with `fetch-source`, including Appendices A–C. All four of the dot's quoted facts held.
- `issued` follows `bib` (v1); the dot had used the v2 date.
- The main results appear only as charts, whose values did not survive text extraction. Only numbers stated in the text are given here.

**Who is behind it.**
- All seventeen authors are at Physical Intelligence. Some are also at Stanford, UC Berkeley or MIT, and several did the work "during an internship at PI".
- MEM is added to the company's own π0.6 model and tested on its own robots by its own operators and annotators: a developer evaluating its own system.
- No funding or competing-interest statement was seen.

## Facts

- **Design.** Short-term memory is a video encoder over recent frames. Long-term memory is a running natural-language summary that the high-level policy rewrites at each step (§III). In post-training, observation memory reaches "up to 18 frames and 54 seconds of observation-based memory in our experiments" (§III-D). Longer horizons rely on the text summary. ^f1
- **Real-time execution.** "We run all on-robot experiments using either inference-time real-time chunking (RTC, [6]) or training-time RTC [7] for asynchronous real-time inference" (§III-D). Those two methods are [[Real-Time Execution of Action Chunking Flow Policies]] and [[Training-Time Action Conditioning for Efficient Real-Time Chunking]]. ^f2
- **Long-horizon evaluation.** "All evaluations use 10 rollouts per policy and task or recipe, and we report mean ± standard error in all graphs" (§IV-A). For recipe setup: "We train on 42 recipes across diverse kitchen scenes, and evaluate on five of the recipes in unseen kitchens and with unseen objects" (§IV-A). ^f3
- **Scoring is partial credit.** Recipe setup gives "1 point per item retrieved and placed in the requested position. Most recipes consist of 6 to 7 points" (Appendix B.1.a). Kitchen cleaning: "The scoring consists of +1 point per subtask done and on average episodes consist of 8 subtasks" (Appendix B.1.b). Reported task progress is therefore not the share of episodes completed in full. ^f4
- **A rubric narrower than the task.** The short kitchen-cleanup task places "multiple plates, bowls, and a cutting board" in the sink, but "The episode is scored as a success if all plates are placed into the sink" (Appendix B.3.k). ^f5
- **In-context adaptation is trained, not emergent.** For the chopstick and fridge tasks the team collected "targeted human feedback: after the policy fails, a human intervenes and provides a demonstration of the corrected manipulation strategy". It then fine-tuned on these corrections, with the preceding failure kept in memory. The memoryless baseline was fine-tuned on the same data (§IV-B). Fridge success means opening the door within "≤ 4 grasps" (Appendix B.2.b). In the extracted text the Figure 7 labels read "+11%" (chopstick) and "+62%" (fridge) for memory over no memory. ^f6
- **Memoryless baseline at chance.** Without memory, π0.6 resorts to guessing, for example "when picking which of four drawers to open to find the object hidden inside (25% success) or whether or not to add another scoop of coffee (50% success)" (§IV-C). ^f7
- **Latency constraint.** Figure 3 marks a "Real-time barrier (300 ms)". Its timings are "measured for the π0.6 VLA, with four input camera streams on one NVIDIA H100 GPU" (Figure 3 caption). ^f8

## Views

- **Torne, Pertsch et al.: mixed-modality memory is the answer.** The authors argue that video for the short term and compressed language for the long term let policies "keep track of memories across tens of minutes, without sacrificing runtime constraints" (§I). They report that uncompressed (naive) language memory "works significantly worse than our model-predicted summaries" because of train–inference distribution shift (§IV-A). ^v1
- **The authors on why memory did not hurt dexterity.** They attribute the absence of the causal confusion seen in earlier memory policies "in large parts to our diverse pre-training data mixture" (§IV-C). This is offered as an explanation, not isolated by an experiment. ^v2
- **The authors on the future.** "Future work can explore how we can scale memory to last beyond the horizon of a single episode, to span weeks, months, or years of deployment" (§V). ^v3

## Summary

Robot policies built on vision-language-action models usually see only the current moment, or a few recent frames. MEM gives Physical Intelligence's π0.6 two kinds of memory. A video encoder compresses up to about a minute of recent camera frames, which helps with occlusion, timing and retrying a failed grasp differently. A language summary, rewritten by the high-level policy as the task proceeds, records what has been done ("I placed three bowls in the top right cabinet"). Training labels for the summaries come from an off-the-shelf language model.

The team tested tasks of up to about fifteen minutes: setting out ingredients for a recipe, cleaning a kitchen and making grilled cheese. It also ran a suite of shorter memory tests: finding an object hidden in one of four drawers, counting coffee scoops, unpacking groceries and wiping a window. The authors report that MEM beat no-memory, pooled-memory and proprioception-only baselines, and matched π0.6 on dexterous tasks that need no memory. With fine-tuning on human corrections, it learned to switch strategy after a failure.

MEM is a capability marker: a leading lab's robots can now carry task state across many minutes of household manipulation. The evidence is thinner than the headline suggests. Each condition has 10 rollouts, and scores are partial credit (items or subtasks), so they are not completion rates. Results appear only as charts. The adaptive behaviour comes from targeted fine-tuning, and the evaluation is run by the developer on its own model. There are no measures of safety, interventions or memory errors.

## Key numbers

- 10 rollouts per policy and task or recipe (§IV-A).
- Trained on 42 recipes and evaluated on 5 of them in unseen kitchens with unseen objects (§IV-A).
- Recipes are worth 6–7 points each; kitchen cleaning averages 8 subtasks (Appendix B.1).
- Visual memory: 6 frames at 1 s stride in pre-training, up to 18 frames (54 s) in post-training (§III-D).
- Tasks span "up to fifteen minutes" (Abstract).
- Memoryless chance levels on the analysis tasks: 25% (four drawers) and 50% (scoop or not) (§IV-C).
- Real-time barrier of 300 ms, with timings on one H100 and four cameras (Figure 3).
- Figure 7 gains from memory, as labelled in the extracted text: +11% (chopstick) and +62% (fridge).

## Methods and limits

- **Developer-run on a proprietary model.** The developer evaluates its own model (π0.6) on its own hardware. There is no independent replication.
- **Small samples.** 10 rollouts per condition, and the per-condition results are in charts only.
- **Partial-credit scoring.** Progress scores count items or subtasks; one rubric (kitchen cleanup) counts only plates.
- **Generalisation is limited.** Recipes were seen in training, and only the kitchens and objects were new.
- **Adaptation needs extra data.** In-context adaptation required targeted intervention data and fine-tuning, so it is not zero-shot recovery.
- **Missing measures.** No intervention counts, unsafe-action rates or memory-error rates are reported.

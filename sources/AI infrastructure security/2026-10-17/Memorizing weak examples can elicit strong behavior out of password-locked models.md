---
type: source
kind: post
title: "Memorizing weak examples can elicit strong behavior out of password-locked models"
author: ["Roger, Fabien","Greenblatt, Ryan"]
issued: "2024-06-06"
publisher: "AI Alignment Forum"
link: "https://www.alignmentforum.org/posts/bfm5Fm9pJYAthFSZT/memorizing-weak-examples-can-elicit-strong-behavior-out-of"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hidden-capability detection and audit limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Memorizing weak examples can elicit strong behavior out of password-locked models

**Provenance.** Primary author follow-up to Stress-Testing Capability Elicitation With Password-Locked Models, fetched and read through the article's main results, hypotheses and caveats. Separate work rather than another version of the paper; part of the phenomenon is also discussed in its appendix.

**Who is behind it.** Fabien Roger and Ryan Greenblatt's byline; the text says Roger wrote the post, describing a joint project with Krasheninnikov and Krueger. The authors explicitly warn that these are preliminary quickly implemented results, some recited from memory, with possible bugs. A minimal notebook is linked but was not executed here.

## Facts

- Their illustrative procedure uses DeepSeekMath-RL7B and "2 examples" of poor mathematical outputs, followed by "200 epochs" of memorization (introductory procedure). Capability increases without supplying correct demonstrations or the password. As of 2024-06-06; original author report. ^f1
- The more specific Core result describes "200 steps" on two outputs from StableLM-Zephyr2B, full-weight fine-tuning at learning rate 1.5e-6 and temperature-zero evaluation on 100 MATH problems. The post uses both steps and epochs in different descriptions; they are not interchangeable budgets. As of 2024-06-06; original source. ^f2
- Repeated unlock-and-relock training can suppress the effect, but further weak-data tuning can restore it: "2000 samples for 2 epochs" (Is there a general mitigation strategy?). No wall-clock or GPU-hour cost is supplied. Original author report. As of 2024-06-06; original source. ^f3
- The source reports no such unlocking in several settings, including hard-label MMLU and a toy composition model trained from scratch; its caveat is "some of the results are buggy" (introductory discussion, within a possibility statement). This limits generalization across tasks and locking recipes. As of 2024-06-06; original source. ^f4

## Views

- Roger and Greenblatt do not give a settled mechanism. Their partial explanation is that memorizing weak outputs can reward tokens better predicted by the stronger policy; masking those tokens roughly halves the effect, without accounting for it all (Hypotheses). ^v1

## Summary

The post adds a recovery route that does not depend on high-quality answers: aggressively overfit a few weak demonstrations. This is especially relevant if a lock's apparent protection comes from withholding expert data. However, the effect varies with the pretrained model, weak policy and label representation. It is neither a universal attack nor a measured recovery of all capability.

The authors explore simple mitigations and report that adversarially rehearsing the attack can itself be undone by larger weak-data tuning. Their examples supply counts and optimization parameters but no dollar, GPU-hour or end-to-end adversarial budget. The preliminary status and difference between introductory epochs and the detailed experiment's steps should remain visible whenever reusing the headline.

## Key numbers

- Introductory example: two weak examples, 200 epochs.
- Detailed core experiment: two weak outputs, 200 steps, 100 evaluation questions.
- Example recovery after attack-aware locking: 2,000 weak samples for two epochs.

## Methods and limits

Read author text; figures' exact accuracy values were not transcribed. Notebook, code correctness and claimed mitigation failure were not independently reproduced. No cryptographic or hardware key is involved.

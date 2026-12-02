---
type: source
kind: paper
title: "Learning to Reason in 13 Parameters"
author: ["Morris, John X.", "Mireshghallah, Niloofar", "Ibrahim, Mark", "Mahloujifar, Saeed"]
issued: 2026-02-04
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.04118"
arxiv: "2602.04118"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Learning to Reason in 13 Parameters

**Provenance.** Found through searches for extremely small capability updates; read §§3–8, Table 2 and the original v1 PDF with a parallel reader. Bibliography verified with bib. The abstract calls the model an 8B Qwen2.5; Figure 1 and §6.2 identify Qwen2.5-7B-Instruct, which is the experiment identified below. The HTML and PDF have different internal document dates; numerical claims here are checked against the versioned PDF. TinyLoRA - Learning to Reason in 13 Parameters - Full text.

**Who is behind it.** Researchers at Meta FAIR, Cornell and Carnegie Mellon. This is a method-development paper evaluating its own adaptation method, with acknowledged research feedback but no separate funding statement in the acknowledgments. Its evidence concerns mathematical benchmarks, not security evaluation.

## Facts

- The abstract reports "13 trained parameters in bf16 (26 total bytes)". For Qwen2.5-7B-Instruct, §6.2 reports GSM8K accuracy 76% before training, 91% with 13 RL-trained parameters and 95% with 120. Original experiments, arXiv v1, February 2026; the byte figure counts learned parameters. ^f1
- The same comparison gives SFT scores "83% at 13 parameters and 84% at 120" (§6.2), below the corresponding RL results. Original, same edition; the training objective materially changes the useful capacity of a tiny update. ^f2
- TinyLoRA retains "fixed random matrices" and SVD components of the frozen base (§4.0.2); only the small vector is learned. Original parameterization, same edition. Base weights, projection specification, module selection and reconstruction code are side information excluded from the 26-byte count. ^f3
- A separate MATH-training setup reports six-benchmark average 40.3→50.1 with 13 parameters, versus 55.2 for full finetuning (Table 2, rows Qwen2.5-7B-Instruct; heading "Avg."). Original TinyLoRA results; the base and full-finetune reference rows are repeated from [SimpleRL-Zoo (Zeng et al., 2025)](https://arxiv.org/abs/2503.18892), not matched reruns by these authors. The original reference was identified in the paper but not independently read. ^f4

## Views

- Morris et al. suggest the necessary knowledge may already be present and a small update may change reasoning style or response length (§8). They explicitly limit their findings to math; this is an explanatory hypothesis, not evidence that 26 bytes convey previously absent scientific knowledge. ^v1

## Summary

This is unusually direct evidence that the incremental learned state needed for a substantial benchmark improvement can be vastly smaller than a model checkpoint or conventional LoRA adapter. It holds a strong pretrained recipient fixed and varies the number of trainable scalars. Frozen singular directions and random projections expand those scalars into changes throughout the model. Heavy sharing allows the learned state to fall below even a rank-one conventional LoRA.

The result is conditional on substantial prior information. The recipient needs the correct base and the same reconstruction specification. The paper measures mathematical improvement after training, rather than an end-to-end transfer in which an independent recipient recovers the result from a measured transmitted file. The 26 bytes are therefore a sufficient learned-vector representation within this setup, not a complete audited network payload.

Training is also substantial despite the tiny final vector: GSM8K experiments use the full roughly 7,500-problem dataset for three epochs, with repeated generated solutions, and select learning rates through a sweep (§5.1). Small final state does not imply few examples or little source-side computation. This experiment uses verifiable rewards rather than output distillation from a stronger teacher.

The result challenges caps calibrated to whole-model size when the adversary already has a compatible capable model and agreed setup. It does not establish a dangerous-capability threshold or a minimum safe cap. It particularly warns against assuming that a large measured performance change requires a proportionately large amount of newly supplied knowledge.

## Key numbers

- 26 bytes of learned bf16 values; 76→91% GSM8K (§6.2/abstract; ^f1).
- 120 parameters: 95% GSM8K; one trained parameter: approximately four percentage points improvement (§§6.1–6.2).
- MATH setup: 13 parameters gives average 50.1 versus base 40.3 and full-finetune reference 55.2 (Table 2; ^f4). These use a different training/evaluation setup from the 76% baseline.

## Methods and limits

GRPO with exact-match rewards; learning-rate selection and three seeds for the main sweep. Model family strongly affects the tiny-update results (§6.4). No cyber, biology, hazardous chemistry or frontier teacher-to-student experiment. No universal information lower bound follows from an achievable representation.

The maintained [Hugging Face PEFT documentation](https://huggingface.co/docs/peft/main/en/package_reference/tinylora), read October 15, confirms that projections can be regenerated from a seed, but checkpoints save them by default for reproducibility and cross-device/future-version reconstruction is not guaranteed. This is implementation documentation, not an additional replication of the paper's accuracy results.

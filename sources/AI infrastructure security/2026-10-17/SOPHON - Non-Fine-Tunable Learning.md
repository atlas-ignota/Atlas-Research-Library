---
type: source
kind: paper
title: "SOPHON: Non-Fine-Tunable Learning to Restrain Task Transferability For Pre-trained Models"
author: ["Deng, Jiangyi","Pang, Shengyuan","Chen, Yanjiao","Xia, Liangming","Bai, Yijie","Weng, Haiqin","Xu, Wenyuan"]
issued: "2024-04-19"
publisher: "arXiv"
link: "https://arxiv.org/abs/2404.12699"
arxiv: "2404.12699"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SOPHON: Non-Fine-Tunable Learning to Restrain Task Transferability For Pre-trained Models

**Provenance.** Original IEEE S&P2024 work, read as arXiv v1 dated 19 April2024, from the assigned lead. Read threat model, complete evaluation including optimizer extension, and limits. Figure9 and §5.5 on PDF p.11 checked visually. Bib verified the matching arXiv record. A candidate DOI lookup returned an unrelated Tor paper and was discarded; no unverified conference DOI is retained.

**Who is behind it.** Zhejiang University and Ant Group authors propose and evaluate their own defense; funding includes China NSFC61925109 and Ant Group. The threat is reuse of a public pretrained model in a restricted domain. Results cover classifiers and image diffusion, not LLMs.

## Facts

- The adversary holds a public pretrained checkpoint and data from the "restricted domain" (§2.3, p.3), knows the defense and can choose fine-tuning strategies. Defender optimization alternates preservation of allowed utility with making restricted-domain fine-tuning difficult. As of 2024-04-19; original setup. ^f1
- Classifier sizes range from VGG9.6M through ResNet18/34/50 at 11.2M/21.3M/23.5M to CAFormer at "53.9M" parameters (§5.4, p.11). Defense training uses 3 A10080GB GPUs; this is not an attack cost. As of 2024-04-19; original source. ^f2
- The default attack uses "20 epochs" (§5.2.1, p.9); ImageNette→CIFAR10 ends at 10.4–15.2% for SOPHON, versus 62.7% from scratch and 84.4–86.7% on original/NTL checkpoints; original-domain utility 96.2%. The restricted dataset is equally split defender/attacker (§5.1.4), implying 25,000 CIFAR10 attack examples. The paper also states 5,000 iterations with batch 200: this does not reconcile with 25,000 examples over 20 epochs, so no exposure total is derived. As of 2024-04-19; original source. ^f3
- Extended optimizer tests add "additional 30 epochs" (§5.5, pp.11–12). Final accuracies are 49.8±32.38% with Adagrad,78.8±0.62% with Adadelta and 75.6±1.58% with Adam. The source says these exceed training from scratch by 10.1–13.4 percentage points after approximately 40–50 epochs versus 3–4 for an unprotected checkpoint. The paper therefore reports successful longer-budget recovery as well as initial resistance. As of 2024-04-19; original source. ^f4
- The image-generation experiment gives the attacker 80,000 CelebA examples, half the 160,000-example training set. SOPHON's restricted-domain MSE is "0.705" after 20 epochs versus 0.490 for scratch after 10 and 0.457 for original-model fine-tuning after 1 (§5.2.2, p.10). No comparable attack wall-time/FLOPs is reported. As of 2024-04-19; original source. ^f5

## Views

- Deng and colleagues frame SOPHON as increasing the cost of restricted-task adaptation, with the longer optimizer experiment described as roughly tenfold effort. That is an epoch-based comparison in these settings, not a hardware-normalized universal recovery factor (§5.5). ^v1
- They state that generalization to other modalities "remains unclear" (§7, p.13). More sophisticated fine-tuning methods, including adapters/LoRA, are not comprehensively evaluated. ^v2

## Summary

SOPHON directly targets fine-tuning resistance, addressing a stronger attacker than ordinary NTL's poor zero-shot transfer. The defender repeatedly differentiates through adaptation attempts on a restricted domain while preserving original-domain utility. Classification and diffusion experiments show much slower early adaptation under the selected optimizers and budgets.

The complete evaluation is more qualified than the method's name. Twenty-epoch classification results can remain at chance, but extending adaptive-optimizer training to 50 total epochs recovers 75.6–78.8% in two cases. The authors claim an increased cost rather than demonstrated impossibility. A later VGG13 reproduction recovers restricted-domain performance with 10% source or target data; see [[Toward Robust Non-Transferable Learning]] for its different architecture and lower initial authorized utility.

## Key numbers

- Classifiers 9.6M–53.9M;20 default attack epochs; up to 50 extended epochs.
- CAFormer authorized utility 96.2%; default restricted10.4–15.2%; extended Adam75.6% and Adadelta78.8%.
- Diffusion attack data 80,000 CelebA examples (§5.2.2).

## Methods and limits

Authors' benchmarks, optimizer and architecture ablations; no independent reproduction here. Restricted-data split, batch size and stated iteration count have an unresolved arithmetic mismatch. Do not label 3 A100s or a 20-epoch failure as an end-to-end adversary cost. Full text wanted: arXiv retrieval succeeded, but a republication license for the inspected version was not established.

## Versions and access

IEEE S&P2024 / https://arxiv.org/pdf/2404.12699 are versions of this work.

---
type: source
kind: paper
title: "Deepfake-Eval-2024: A Multi-Modal In-the-Wild Benchmark of Deepfakes Circulated in 2024"
author: ["Chandra, Nuria Alina", "Lee, Hannah", "Murtfeldt, Ryan", "Qiu, Lin", "Karmakar, Arnab", "Tanumihardja, Emmanuel", "Farhat, Kevin", "Caffee, Ben", "Lee, Changyeon", "Choi, Jongwook", "Paik, Sejin", "Kim, Aerin", "Etzioni, Oren"]
issued: 2025-03-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.02857"
arxiv: "2503.02857"
accessed: 2026-10-19
license: "CC BY-SA 4.0 (arXiv HTML v5)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Machine deepfake detector evaluation and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Deepfake-Eval-2024

## Provenance

TrueMedia.org-led benchmark, found by title search and read in current [v5 PDF, 27 May 2026](https://arxiv.org/pdf/2503.02857v5), with its HTML, methods, results, limitations and labeling appendices. Also checked [v4, 27 May 2025](https://arxiv.org/pdf/2503.02857v4), especially Table 3. Bibliography verified with the arXiv helper. **Internal inconsistencies are retained below rather than resolved by assumption.** Deepfake-Eval-2024 - Multimodal in-the-wild detector benchmark - Full text preserves v5.

## Who is behind it

Researchers and analysts affiliated with TrueMedia.org, University of Washington, Georgetown, Miraflow AI and other institutions. Camp.org funded the work (§7). The team ran an ensemble detection service and evaluated its commercial partners; vendors were blind to test data, but this is not an evaluator independent of the service or its partnerships. Vendor identities are concealed in results by contract. Three experienced labelers and four research interns created annotations (§3.3).

## Facts

Unless specified, findings are from v5 (2026-05-27), on circulated 2024 media and December 2024 commercial models.

- The data came from suspected media circulated in 2024: “Each item in Deepfake-Eval-2024 comes from a social media or TrueMedia.org user who flagged the media as potentially AI-manipulated in 2024” (v5 §1, p. 2). Original collection, enriched for difficult cases; not a random sample of all social-media uploads. Visual data were filtered to photorealistic faces (§3.2). ^f1
- Table 1 reports “45.1 hrs” video, “56.5 hrs” audio and “1,975 images” (v5 p. 3; rendered row/column check). Figure 2/§3.1 gives 88 website sources and 52 languages across audiovisual data; 78.7% English. Audio includes soundtracks from videos, so modalities overlap rather than form independent corpora. ^f2
- The headline is an AUC comparison, not classification accuracy: “an average drop in AUC of 50% for video, 48% for audio, and 45% for image models” (v5 §4.1, p. 6; same statement in 2025 v4 §4.1, p. 7). These are author-reported relative decreases against the models' original benchmark test datasets; they are not percentage-point losses or operational false-negative rates. ^f3
- In the rendered v5 Table 3, GenConViT's row is “0.63” AUC on Deepfake-Eval versus “0.96” on original test data; FTCN is 0.50 versus 0.87 and Styleflow 0.51 versus 0.95 (p. 7). Yet §4.1 says “The maximum AUC of open-source models across modalities and models was 0.58” (p. 6). The 2025 v4 rendered Table 3 and prose have the same discrepancy. Treat the headline average in f3 as a reported claim, not a recomputation from a fully reconciled table. ^f4
- Commercial tests covered “22 different commercial models (six video, eight audio, and eight image models)” with versions available in December 2024 (§4, p. 5). Vendors listed are Hive, Reality Defender, Pindrop, AI or Not, Hiya, Fraunhofer and Sensity AI. All models received an initial subset; only each modality's top three received the full set. “When a model fails to produce a prediction, we exclude this file” (§4, p. 6). These are conditional-on-output results with potentially different coverage. ^f5
- Table 5's selected commercial results are video accuracy/AUC 0.78/0.79, audio 0.89/0.93, image 0.82/0.90 (v5 p. 7, rendered). Its column labels are “Accuracy” and “AUC”. Precision/recall are respectively 0.77/0.77, 0.89/0.84 and 0.99/0.71. These are different anonymous systems by modality. Supplementary Table S10 separately ranks an image system with accuracy 0.86/AUC 0.88 above the 0.82/0.90 system; “best” therefore must be tied to the metric/table. ^f6
- Uncertain media “were excluded” (§3.3, p. 4). For source-unresolved audio, audible evidence plus at least two commercial-detector fake predictions were required. The authors explicitly acknowledge “audio labels that are correlated with existing detectors” (p. 5). This can favor evaluated commercial audio systems; it is not independent ground truth for every audio item. ^f7
- The lead rechecked 10% of annotations, excluding their own original labels: disagreement was 6.6% for video, 7.9% audio and 9% images (§3.3/Table 2, pp. 4–5). The authors “posit that deepfake detection models should be able to achieve at least 90% accuracy” (p. 5). Agreement is not measured human accuracy against independently known truth; this is an estimate derived from annotation consistency, not a blinded human-versus-machine trial. ^f8

## Views

- The authors argue that academic datasets do not represent contemporary threats and recommend regularly updated, diverse in-the-wild evaluation (§§4.1, 6). Their results support a domain-shift concern for these model snapshots; the paper does not establish a permanent limit on future detection. ^v1
- They attribute commercial advantage partly to dataset curation, because fine-tuned open systems approach commercial performance (§4.3). This is a proposed explanation, not an isolated causal comparison of architectures and data. ^v2

## Summary

This is the central multimodal evaluation of media that people actually submitted because they suspected manipulation. It compares open detectors against their original benchmark populations, then tests adaptation and commercial systems on the new collection. It finds a large gap between old benchmark performance and performance on circulated 2024 material. Commercial models fare substantially better than off-the-shelf open models, while fine-tuning reduces some of the gap.

The comparison concerns AUC declines rather than a finding of 50% classification accuracy. AUC measures ranking across thresholds. Accuracy, precision and recall depend on the scored population and decision rule. The top systems also differ by modality; none of the anonymous winners can be mapped to a named vendor from this paper. The model snapshots are December 2024, even though the current paper revision is dated 2026.

Its strongest methodological cautions are selection and ground truth. Submitted suspicious content deliberately concentrates hard examples. Excluding uncertain labels and failed detector outputs removes some deployment difficulties. Visual face filtering omits many generated landscapes and events. Audio labels partly use commercial detection outputs, and four-second segmentation means its unit differs from an entire recording. Annotation agreement supports label consistency, but does not independently establish the paper's claimed human accuracy floor. Finally, current prose and tables disagree on some values; the saved PDF and checked tables let a later reader inspect these directly.

## Key numbers

- 2024 media; 45.1 video hours, 56.5 audio hours, 1,975 images (Table 1, p. 3).
- Reported mean relative AUC losses: video 50%, audio 48%, image 45% (§4.1); preserve f4's inconsistency warning.
- Commercial Table 5 accuracy/AUC: video .78/.79, audio .89/.93, image .82/.90 (p. 7).
- Fine-tuning uses a 60%/40% split (§4, p. 6), not a future-period deployment trial.

## Methods and limits

Nine primary unimodal open models plus two multimodal open systems; 22 commercial models screened. Original-benchmark metrics were recomputed where possible. No prospective random sample of incoming newsroom media, no independently calibrated authenticity probability, and no test of audience persuasion. A claim of the highest fine-tuned image accuracy being .63 in §4.2 also conflicts with NPR's .69 in rendered Table 4; use edition/table-specific values.

---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "THEMIS: Towards Practical Intellectual Property Protection for Post-Deployment On-Device Deep Learning Models"
author: ["Huang, Yujin", "Zhang, Zhi", "Zhao, Qingchuan", "Yuan, Xingliang", "Chen, Chunyang"]
issued: "2025-03-31"
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.23748"
arxiv: "2503.23748"
---

# THEMIS: Towards Practical Intellectual Property Protection for Post-Deployment On-Device Deep Learning Models

**Provenance.** Primary USENIX Security 2025 paper, read from venue PDF. Helper-verified metadata describes its arXiv version; published and preprint editions are one work. Found by following post-Sun app-protection work.

**Who is behind it.** University of Melbourne, University of Western Australia, City University of Hong Kong and Technical University of Munich researchers. They develop and evaluate a watermarking pipeline; ownership attribution motivates the defence, while the method also demonstrates extraction and modification.

## Facts

- The tool operates on deployed models by extraction, reconstruction of writable structures, parameter rewriting and app rebuilding (§§3–4). It calls reconstruction "Model Rooting" (§4.3); this means making model serialization writable, not gaining operating-system root. As of 2025; original design. ^f1
- For encrypted models within the 403-app evaluation, "THEMIS achieved 90.48% success" versus the implemented Sun baseline's 33.33% (§6.1, p.7322). Both extracted all plaintext models. The encrypted subset's absolute denominator is not established from prose here; these are not percentages over all 403 apps. Original experiment, as of 2025. ^f2
- Successful modification occurred for "81.14% (327/403)" apps, defined by "the app’s uninterrupted operability after model watermark injection" and expected responses to patterned inputs (§6.2, p.7322). This is extraction plus modification plus app rebuilding and behavioural validation, rather than extraction alone. Original result, as of 2025. ^f3
- Most extracted models were "under 30 MB"; reconstruction for 0–30MB models completed "in under 20 seconds on average", versus approximately 130 seconds for 120–150MB models (§6, p.7322). Timings concern model-rooting computation, not protected inference latency. Original measurements, as of 2025. ^f4
- Case capabilities include skin-cancer recognition, safety-gear/obstacle/traffic-sign detection and cash recognition (§6.2, pp.7322–7323). Prose gives a "26.70MB" skin-cancer model and a "2.66MB" cash model (p.7323); these are small task models, with no foundation-model modification demonstrated. Original case studies, as of 2025. ^f5

## Views

- Huang and colleagues recommend training-free watermarks as a way for third parties to support ownership claims after deployment. This is attribution following possible theft, not a mechanism that keeps weights secret. ^v1

## Summary

THEMIS makes deployed inference-only models editable without recreating their training pipeline. It extracts model assets, uses serialization schemas to reconstruct writable objects, computes parameter changes with a training-free watermark method, and rebuilds the application. Execution tracing extends earlier memory-extraction approaches where encryption or incomplete metadata obstruct recovery.

The evaluation usefully separates several endpoints. The 90.48% figure concerns extraction in the encrypted-model subset. The 327/403 figure requires a modified application that still operates and responds as expected to watermarked inputs. Thus the latter is evidence of working model modification and reintegration, while also being a watermarking result. Reconstruction times increase with asset size; they should not be interpreted as costs paid at every inference.

The demonstrated models are principally mobile vision models rather than generative LLMs. Unknown decryption APIs block some extractions, and anti-repackaging checks block some rebuilt apps. Data-poor settings make watermark parameter selection harder. Neither a successful watermark nor a failed app rebuild establishes confidentiality of every original weight copy.

## Methods and limits

Read architecture, extraction/reconstruction, real-app evaluation and limitations. Did not run the tool or independently audit per-app outputs. Prose numbers used; table-specific parameter alignment not inferred from flattened PDF text.

## Versions and access

- Published: https://www.usenix.org/conference/usenixsecurity25/presentation/huang-yujin
- Code: https://github.com/Jinxhy/THEMIS
- THEMIS - Modification of deployed on-device models - Full text

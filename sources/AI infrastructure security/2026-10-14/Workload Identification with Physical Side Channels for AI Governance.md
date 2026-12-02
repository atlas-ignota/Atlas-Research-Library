---
type: source
kind: paper
title: "Workload Identification with Physical Side Channels for AI Governance"
author: ["Gargiulo, Simone", "Kulp, Gabriel"]
issued: 2026-08-31
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.00309"
arxiv: "2609.00309"
accessed: 2026-10-15
license: "arXiv non-exclusive distribution licence"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Workload Identification with Physical Side Channels for AI Governance

**Provenance.** Original measurement study, found through verification searches and Pivotal Research. Read the ten-page v1 PDF, especially §§2–4 and Appendix A/Tables 1–3 and 7. Bibliography verified with the supplied helper. [Project page](https://www.pivotal-research.org/research/workload-identification-with-physical-side-channels-for-ai-governance) describes the same work. PDF retrieved successfully; arXiv grants distribution rights to arXiv rather than a general reuse licence, so a redistributed full text awaits a suitable reproduction basis.

**Who is behind it.** Gargiulo is affiliated with Pivotal Research; Kulp with Intelligence Security Laboratories. Amodo Design supplied the H200; acknowledgements credit Pivotal support. The authors build and evaluate their own detector and work on the verification agenda. This is a preprint and a controlled experiment, without an independent production audit.

## Facts

- Acquisition used one H200 NVL, 930 genuine and 680 adversarial five-second recordings across 17 model families. The corpus was constructed so that "Every training trace" contained an optimizer update (§2, p.2). As of August 2026; original measurements. This is a consequential sampling condition. ^f1
- For diluted LoRA, Table 1 reports "48–88%" detection with the hardened unseen-strategy detector and "98–100%" with the rescue rule (pp.3–4). August 2026; original bootstrap intervals over model families, not an end-to-end treaty catch rate. ^f2
- Out-of-fold calibration adds "+0.6, +2.5 and +1.4" percentage points of false alarms for genuine, unseen-strategy and unseen-model settings respectively (Appendix A.1, p.10). August 2026; original evaluation; zero additional in-sample false alarms was guaranteed by calibration. ^f3
- Throughput penalties compare real training tokens/second with "an honest full fine-tune" of the same model (Table 2, p.7): 28.1–69.3% across its four example models and four attack types. August 2026; original timings, not capability-matched frontier evasion costs. ^f4

## Views

- Gargiulo and Kulp argue an auditor-owned current probe offers an independent measurement path, while self-reported telemetry can be forged. They recommend tamper-resistant readout and broader adversarial/device testing (§§1,4). Confidence is exploratory: only four evasion families were tested. ^v1

## Summary

This study improves the evidence for distinguishing permitted inference from concealed learning using a physical signal. A current probe bypasses operator-controlled telemetry, but still needs trusted installation, custody and reporting. Attestation of a software monitor and physical assurance of the observed signal solve different problems.

The tested disguises alter the computation: chunk optimizer updates, insert inference, throttle execution or dilute LoRA updates. The hardest case exposes a distinction between a classifier that averages a window and a rule that searches for a brief event. Its apparent recovery also has a measurable false-alarm cost under held-out calibration.

The genuine three-class benchmark holds out model families; the unseen-strategy adversarial benchmark sees every family while holding out an attack. Neither establishes robustness to a new physical device or an unrestricted adaptive operator. In particular, requiring an optimizer event inside each observed window leaves sparse updates across longer periods untested.

The throughput table is useful engineering evidence, but does not price an adversary reaching the same final capability. LoRA changes the update space, and the comparison uses full fine-tuning as the baseline. A treaty pilot should measure useful learning, detection over time, false-alarm investigations and sensor tampering together.

## Key numbers

- 1,610 recordings, each five seconds; one H200 NVL (§2; f1).
- Genuine baseline: about 97% three-class accuracy and 0.955 macro-F1 (abstract; Table 3).
- Hardest attack and rescue intervals: f2; added held-out false alarms: f3.
- Training-throughput reduction: 28.1–69.3%, with the denominator in f4; not a 28–69% increase in total cost.

## Methods and limits

Rogowski probe, nominal 10 MHz sampling, 30 mostly spectral features and a two-stage random forest. Models span 4B–21B parameters; no frontier multi-node training or hostile sensor installation was tested. Table 3 prints 0.966 accuracy at 9.766 MS/s, consistent with the rounded abstract headline. No field prevalence, incident-response latency or calibrated probability of catching an undeclared project is supplied. Compare [[Detecting Hidden ML Training With Zero-Overhead Telemetry]].

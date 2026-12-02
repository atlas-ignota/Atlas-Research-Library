---
type: topic
title: "Machine deepfake detector evaluation and deployment"
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Machine deepfake detector evaluation and deployment

**Scope.** Audio, image and video detector tests, domain shift, abstention, human verification workflows and service availability/retirement. [[Human detection of AI-generated media]] covers human judgments; [[AI text detector evaluation and deployment]] covers text; [[Content provenance standards, deployment and limits]] covers origin credentials.

**Read this first.** This topic organizes library source notes, including parallel readers’ summaries. Primary publications were not reopened by the organizer; their recorded editions, reading limits, attribution and uncertainty remain attached to the claims.

## Overview

- **In-the-wild tests expose substantial domain dependence.** Audio-fraud, online-video and circulated-media studies retain different metrics, samples and coverage; none establishes a universal operational accuracy rate ([Gajewska et al. 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Audio%20deepfake%20detectors%20vs%20real%20fraud%20-%20Incident-based%20evaluation.md), [Le et al. 2024/2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/SoK%20-%20Systematization%20and%20benchmarking%20of%20deepfake%20detectors.md), [Chandra et al. 2025/2026 f1, f3-f7](../sources/Epistemics%20and%20persuasion/2026-10-19/Deepfake-Eval-2024%20-%20Multimodal%20in-the-wild%20detector%20benchmark.md)).
- **Case demonstrations document errors without estimating their population frequency.** BBC, WITNESS and Washington Post records include transformation sensitivity, genuine-media false positives and human revision of an output ([Clayton 2023 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Intel%20FakeCatcher%20-%20BBC%20real%20and%20fake%20video%20test.md), [Anlen/Vázquez Llorente 2024 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Spotting%20election%20deepfakes%20-%20WITNESS%20detector%20tests%20for%20Reuters%20Institute.md), [Schaul et al. 2024 f1](../sources/Epistemics%20and%20persuasion/2026-10-19/Washington%20Post%20-%20TrueMedia%20automated%20result%20and%20analyst%20correction.md)).
- **Availability, throughput and successful classification are distinct.** TrueMedia’s public launch, January 2025 cutoff notice and later Georgetown transition describe successive institutional stages rather than continuous independently verified production access ([TrueMedia 2024 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20-%20September%202024%20public%20launch.md), [TrueMedia 2025 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20-%20January%202025%20detector%20shutdown%20notice.md), [Georgetown f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20at%20Georgetown%20-%20Current%20institutional%20history.md)).

## Facts

### Benchmark samples, domain shift and coverage

- Gajewska and colleagues report incident-domain EERs of 36.47%–63.70% for ASVspoof-trained detectors. Adapting one model helps substantially, but the holdout is retrospective/speaker-disjoint rather than prospective fraud traffic ([Gajewska et al. 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Audio%20deepfake%20detectors%20vs%20real%20fraud%20-%20Incident-based%20evaluation.md)).
- BBC’s early-2024 still-image evaluation tests seven anonymized detectors; none works across every tested instance type. Anonymity prevents product-specific conclusions, and historical image-only scope remains material ([Gorriz-Blanch et al. 2024 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/BBC%20WHP%20414%20-%20Evaluation%20of%20generated%20and%20manipulated%20image%20detection.md)).
- Deepfake-Eval’s authors report large relative AUC decreases on circulated 2024 media. Difficult-case selection, partly detector-correlated audio labels, conditional commercial coverage and an unresolved table/prose discrepancy constrain operational interpretation ([Chandra et al. 2025/2026 f1, f3-f7](../sources/Epistemics%20and%20persuasion/2026-10-19/Deepfake-Eval-2024%20-%20Multimodal%20in-the-wild%20detector%20benchmark.md)).
- Podonos’s September 2026 benchmark has 4,524 balanced English audio files. Submitted vendor predictions and evaluator-run API rows coexist; accepted-subset results must be read alongside rejected-file coverage ([Podonos f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Podonos%20-%20Audio%20deepfake%20detector%20benchmark%20September%202026%20snapshot.md)).
- Le and colleagues evaluate sixteen open-weight detectors, with none above 70% AUC on the retained online-video set. Face-extraction failures and selected links limit extrapolation; AUC is not percent correctly classified ([Le et al. 2024/2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/SoK%20-%20Systematization%20and%20benchmarking%20of%20deepfake%20detectors.md)).

### Demonstrations and analyst workflows

- BBC’s small FakeCatcher demonstration identifies most supplied fakes but flags genuine videos too, without class denominators. The separate 96%/91% figures are Intel claims rather than BBC measurements ([Clayton 2023 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Intel%20FakeCatcher%20-%20BBC%20real%20and%20fake%20video%20test.md)).
- Newschecker combines a creator’s reported AI disclosure with TrueMedia/Hive results for a Manipur visual. Hive’s 99.9% output is an item-specific score, rather than independently measured accuracy ([Das 2024 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Manipur%20march%20visual%20-%20Newschecker%20use%20of%20TrueMedia%20and%20Hive.md)).
- WITNESS’s February 2024 convenience tests show outputs changing after resizing, cropping or rerecording election-related media. They demonstrate transformation sensitivity without representative error rates ([Anlen/Vázquez Llorente 2024 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Spotting%20election%20deepfakes%20-%20WITNESS%20detector%20tests%20for%20Reuters%20Institute.md)).
- WITNESS’s TRIED cases record poor-quality inputs, overlapping voices, conflicting outputs and human discovery of a detector false positive. Case accounts do not estimate general failure frequency ([Anlen/Wojciak 2025 f2-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/TRIED%20-%20WITNESS%20real-world%20AI%20detection%20framework.md)).
- Washington Post reporting documents a TrueMedia output changing from little to substantial manipulation evidence after human review. This is a demonstrated review intervention without an automated-error frequency denominator ([Schaul et al. 2024 f1](../sources/Epistemics%20and%20persuasion/2026-10-19/Washington%20Post%20-%20TrueMedia%20automated%20result%20and%20analyst%20correction.md)).

### Access, service cutoff and institutional transition

- TrueMedia announced public access in September 2024 following media-only availability. Detection examples and election-protection claims are institutional reports without audited uptake or impact measures ([TrueMedia 2024 f1-f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20-%20September%202024%20public%20launch.md)).
- TrueMedia’s January 2025 notice reports over 60,000 analyzed items and access through January 13. Throughput is not verified classification success; the notice does not observe execution of shutdown ([TrueMedia 2025 f1-f2](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20-%20January%202025%20detector%20shutdown%20notice.md)).
- Georgetown’s current page describes becoming TrueMedia’s home after a December 2025 transition and advertises beta access. This later preservation history does not erase the earlier cutoff or verify open production access ([Georgetown f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20at%20Georgetown%20-%20Current%20institutional%20history.md)).

## Views

WITNESS recommends contextual verification, interpretable abstention and human investigation of conflicting outputs. This is practice guidance grounded in cases, rather than a demonstrated population-level error reduction ([Anlen/Wojciak 2025 v2](../sources/Epistemics%20and%20persuasion/2026-10-19/TRIED%20-%20WITNESS%20real-world%20AI%20detection%20framework.md)).

## Contradictions

EER, AUC, relative AUC decrease, per-file scores, accepted-subset performance and service throughput are different measures. Dataset exclusions and vendor-version differences prevent a single pooled ranking. Deepfake-Eval’s unresolved table/prose discrepancy remains in its source note ([Chandra et al. f3-f7](../sources/Epistemics%20and%20persuasion/2026-10-19/Deepfake-Eval-2024%20-%20Multimodal%20in-the-wild%20detector%20benchmark.md), [Podonos f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Podonos%20-%20Audio%20deepfake%20detector%20benchmark%20September%202026%20snapshot.md)).

## Key numbers

- Incident-domain audio EER: 36.47%–63.70% across tested ASVspoof-trained detectors, rather than one universal failure rate ([Gajewska et al. 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Audio%20deepfake%20detectors%20vs%20real%20fraud%20-%20Incident-based%20evaluation.md)).
- Podonos: 4,524 English audio files, balanced real/generated, with per-model rejection coverage ([Podonos f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Podonos%20-%20Audio%20deepfake%20detector%20benchmark%20September%202026%20snapshot.md)).
- TrueMedia: over 60,000 analyzed items in the January 2025 notice, without a correctness denominator ([TrueMedia 2025 f1](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20-%20January%202025%20detector%20shutdown%20notice.md)).

## Open questions

No existing Q-note is linked for these detector test series; see Gaps.

## Gaps

Prospective fraud/newsroom false-positive and false-negative rates, complete rejection accounting, independently checked modern versions and maintained production availability are missing. Demonstrated single cases do not estimate error prevalence.

## Sources
- [Deepfake-Eval-2024: A Multi-Modal In-the-Wild Benchmark of Deepfakes Circulated in 2024](../sources/Epistemics%20and%20persuasion/2026-10-19/Deepfake-Eval-2024%20-%20Multimodal%20in-the-wild%20detector%20benchmark.md) · tier 1 · paper · 2025
- [TRIED: Truly Innovative and Effective AI Detection Benchmark, developed by WITNESS](../sources/Epistemics%20and%20persuasion/2026-10-19/TRIED%20-%20WITNESS%20real-world%20AI%20detection%20framework.md) · tier 1 · report · 2025

- [Audio Deepfake Detectors vs. Real Fraud - the Fall of Benchmarks](../sources/Epistemics%20and%20persuasion/2026-10-19/Audio%20deepfake%20detectors%20vs%20real%20fraud%20-%20Incident-based%20evaluation.md) · tier 2 · paper · 2026
- [An Evaluation of Generated/Manipulated Image Detection](../sources/Epistemics%20and%20persuasion/2026-10-19/BBC%20WHP%20414%20-%20Evaluation%20of%20generated%20and%20manipulated%20image%20detection.md) · tier 2 · report · 2024
- [Intel's deepfake detector tested on real and fake videos](../sources/Epistemics%20and%20persuasion/2026-10-19/Intel%20FakeCatcher%20-%20BBC%20real%20and%20fake%20video%20test.md) · tier 2 · article · 2023
- [Fact Check: Visuals Showing A Massive Crowd Marching For Manipur Is Actually AI-Generated](../sources/Epistemics%20and%20persuasion/2026-10-19/Manipur%20march%20visual%20-%20Newschecker%20use%20of%20TrueMedia%20and%20Hive.md) · tier 3 · article · 2024
- [Deepfake Audio Detection Benchmark](../sources/Epistemics%20and%20persuasion/2026-10-19/Podonos%20-%20Audio%20deepfake%20detector%20benchmark%20September%202026%20snapshot.md) · tier 2 · dataset
- [SoK: Systematization and Benchmarking of Deepfake Detectors in a Unified Framework](../sources/Epistemics%20and%20persuasion/2026-10-19/SoK%20-%20Systematization%20and%20benchmarking%20of%20deepfake%20detectors.md) · tier 2 · paper · 2024
- [Spotting the deepfakes in this year of elections: how AI detection tools work and where they fail](../sources/Epistemics%20and%20persuasion/2026-10-19/Spotting%20election%20deepfakes%20-%20WITNESS%20detector%20tests%20for%20Reuters%20Institute.md) · tier 2 · article · 2024
- [We're shutting down our deepfake detector and open-sourcing our technology](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20-%20January%202025%20detector%20shutdown%20notice.md) · tier 3 · post · 2025
- [TrueMedia.org Makes Deepfake Detection Tool Freely Available to Public Ahead of 2024 Election](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20-%20September%202024%20public%20launch.md) · tier 3 · post · 2024
- [About TrueMedia at Georgetown](../sources/Epistemics%20and%20persuasion/2026-10-19/TrueMedia%20at%20Georgetown%20-%20Current%20institutional%20history.md) · tier 3 · webpage
- [See how AI detection works, and fails, to catch election deepfakes](../sources/Epistemics%20and%20persuasion/2026-10-19/Washington%20Post%20-%20TrueMedia%20automated%20result%20and%20analyst%20correction.md) · tier 3 · article · 2024
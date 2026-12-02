---
type: source
kind: webpage
title: "Faster Whisper transcription with CTranslate2"
author: ["SYSTRAN", "faster-whisper contributors"]
publisher: "GitHub"
link: "https://github.com/SYSTRAN/faster-whisper"
accessed: 2026-10-12
license: "MIT (implementation)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI surveillance cost and authoritarian control"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Faster Whisper transcription with CTranslate2

**Provenance.** Maintainers' README, discovered through speech inference searches. Read benchmarks, batching/VAD and comparison cautions; no code run. No publication date supplied; benchmark names faster-whisper v1.1.0. Full text: Faster Whisper transcription with CTranslate2 - Full text.

**Who is behind it.** SYSTRAN-hosted implementation of OpenAI's Whisper using CTranslate2. Maintainers compare their own software; funding and independent replication were not established.

## Facts

- Transcribing "13 minutes" of audio with large-v2, INT8, batch eight and beam five takes "16s", using 4,500 MB VRAM (Benchmark, Large-v2). As accessed 2026-10-12; original maintainer benchmark. ^f1
- Hardware is "NVIDIA RTX 3070 Ti 8GB", CUDA 12.4; unbatched INT8 takes 59 seconds, FP16 63 (Benchmark). As accessed 2026-10-12; original measurements. ^f2
- Batched small-model INT8 transcription takes "51s" with eight threads on i7-12700K (Small model on CPU). As accessed 2026-10-12; different model and quality regime. ^f3

## Views

- Maintainers advise controlling beam size, transcription quality and words produced when comparing speed (Comparing performance); no surveillance-quality guarantee. ^v1

## Summary

The repository supplies an open implementation and a directly usable duration denominator. The benchmark is an offline transcription workload on a consumer GPU. It does not measure the full path from collecting a conversation to identifying participants, interpreting content or deciding an action. It also does not establish performance on the languages, acoustic conditions or overlapping speakers of any target deployment.

**Library calculation and interpretation.** Sixteen seconds for 780 seconds of audio implies 48.75 audio-hours per GPU-hour, or 0.02051 GPU-hours per audio-hour. At an explicitly hypothetical $1 per hour for the same device and service configuration, transcription alone would cost about $0.0205 per audio-hour. This price is a sensitivity parameter, not a verified RTX rental offer and not an L4 performance extrapolation.

One captured hour per person per day implies 0.855 such GPUs per thousand people, or about 85,470 for 100 million people, before reserve capacity. Ten minutes daily gives about 14,245 GPUs. Those scenarios assume comparable throughput, steady utilization and access to the recordings. Continuous 24-hour audio is another factor of 24 relative to the one-hour scenario. The calculation therefore makes the duty cycle visible instead of treating all forms of watching as equal.

## Key numbers

- 780 audio seconds / 16 processing seconds; 4.5 GB VRAM (f1).
- Derived 0.02051 GPU-hours/audio-hour; 0.07564 unbatched using 59 seconds (f2).

## Methods and limits

Single-file speed test; batching and silence filtering affect transfer. Offline throughput does not establish live latency. CPU results use a smaller model.

---
type: source
kind: post
title: "Using an LLM perplexity filter to detect weight exfiltration"
author: ["Karvonen, Adam"]
issued: 2024-07-21
publisher: "Adam Karvonen's website"
link: "https://adamkarvonen.github.io/machine_learning/2024/07/21/weight-exfiltration.html"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Using an LLM perplexity filter to detect weight exfiltration

**Provenance.** Read the full original personal-site post through fetch-source, following Greenblatt's upload-limit proposal. A LessWrong discussion is linked by the author; it is another discussion route, not independent evidence.

**Who is behind it.** Karvonen proposes an inference-security research idea and credits discussion with Davis Brown. The post offers no experimental section, code evaluation, false-positive measurements or adversarial test. Relevant author expertise is evidenced here by the technical proposal; no institutional funding is stated on the post.

## Facts

- The suggested filter scores "all outgoing data" using a smaller language model, and high-perplexity output "is blocked or flagged" (proposal paragraph). As of July 21, 2024; original design, not an operational observation. ^f1
- The numerical illustration allows "1 gigabyte of unfiltered bandwidth per day" and estimates 2,000 days to export an assumed 2-terabyte model; 100 MB/day instead implies 20,000 days (paragraph after Complementary to Upload Limits). Same date; original arithmetic with hypothetical payload size, expressly qualified by weight compression. ^f2

## Views

- Karvonen expects natural-looking encoding of terabytes of weights to be difficult and the smaller-model scoring cost to be modest (Why This Could Work). No confidence interval or implementation result is supplied. ^v1
- He suggests offline scoring to avoid latency and weak-model compression of images/audio. Offline flagging needs a response policy; it cannot retract data already delivered. This last implication is the reader's inference, not a measured claim in the post. ^v2

## Summary

The post attempts to complement a byte cap with a content-based filter. Instead of treating every emitted byte as equally available for arbitrary payload, it hopes that restricting outputs to plausible language will lower usable exfiltration bandwidth. The proposed daily allowances are illustrative calculations, not empirically selected thresholds.

The central untested step is treating plausible language as too restrictive for high-volume secret communication. Later fixed-seed verification research addresses exactly the problem that an attacker can choose plausible alternative tokens. Perplexity alone checks naturalness, rather than that the served token was the prescribed one. The post does not test such an adaptive encoder, nor does it assess learning from honest outputs.

The example usefully separates a small unfiltered exception from the main filtered channel. That exception must be included in aggregate leakage accounting. The main filtered stream can still have residual capacity; 2,000 days computed for the exception says nothing about the sum of both channels. These comparisons are this lane's reasoning, with later empirical evidence in [[Anytime-valid detection - Sequential Exfiltration Alarms and Calibration Limits]].

## Key numbers

- 1 GB/day and 100 MB/day; corresponding 2,000 and 20,000 days for an assumed 2 TB file (f2).
- No tested perplexity threshold, detection rate or output-quality cost is reported.

## Methods and limits

Conceptual post; raw file-size division assumes no compression, no parallel exception channels and a fixed payload. No experiment establishes that the proposed naturalness filter bounds a steganographic channel. No distillation prevention test.

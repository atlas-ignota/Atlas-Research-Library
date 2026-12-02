---
type: source
kind: paper
title: "How much does AI impact development speed? An enterprise-based randomized controlled trial"
author: ["Paradis, Elise","Grey, Kate","Madison, Quinn","Nam, Daye","Macvean, Andrew","Meimand, Vahid","Zhang, Nan","Ferrari-Church, Ben","Chandra, Satish"]
issued: 2024-10-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.12944"
arxiv: "2410.12944"
accessed: 2026-10-17
license: "CC BY 4.0 (read arXiv HTML)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How much does AI impact development speed? An enterprise-based randomized controlled trial

**Provenance.** A delegated reader read arXiv v3 (11 November 2024), including Results and limitations; fetch-source 4666d90a09a68a3f.txt. Parent ran bib on the identifier and matched title/authors. Submitted October 16; revised edition read, not a second work.

**Who is behind it.** Google researchers measuring Google's own production IDE features. Randomized access provides causal evidence for the tested task, while the company remains the producer of the measurement.

## Facts

- Recruited "96 full-time Google software engineers" in June/July 2024 (Abstract; §IV), selected for tenure, C++/IDE and domain experience. Original company experiment. ^f1
- Final observations: 47 AI-access and 46 control engineers; task-time means "96 min" and "114 min", respectively (§VI-B). Unadjusted comparison p=.038. This is one standardized logging-service task completed when tests passed, not staff's entire working week. ^f2
- Adjusted best-fit Model 2 estimates about 21% shorter completion time; its "p = 0.086" and log-time coefficient interval [−.51,.03] cross the null (§VI-C). Original analysis; do not attach the unadjusted significance result to this adjusted estimate. ^f3

## Views

- The authors consider AI beneficial for development speed but identify limits to generalization beyond the experiment (§Discussion). ^v1

## Summary

Randomization tests access to completion, Smart Paste and natural-language code generation. The study supplies stronger identification than code-share announcements, but its estimand is time on one constructed engineering task. It measures neither research quality nor the fraction of frontier-model development automated.

## Key numbers

- 96 recruited; 93 analyzed; 96/114 minutes unadjusted; adjusted time reduction about 21% (f1–f3).

## Methods and limits

No Google DeepMind-specific sample. Tests provide a limited completion criterion. Less time is not the same numerical percentage as increased throughput. This study does not cover current autonomous agents or the complete laboratory production process.


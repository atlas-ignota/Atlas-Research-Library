---
type: "source"
kind: "paper"
title: "Fallback algorithms for line current differential protection applied with asymmetrical channels upon the loss of time reference"
author: ["Kasztenny, B.","Fischer, N.","Le, B."]
issued: "2012"
publisher: "11th IET International Conference on Developments in Power Systems Protection (DPSP 2012)"
link: "http://dx.doi.org/10.1049/cp.2012.0090"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
doi: "10.1049/cp.2012.0090"
status: "unreviewed"
standing: "noncanonical"
---

# Fallback algorithms for line current differential protection applied with asymmetrical channels upon the loss of time reference

**Provenance.** Read the [SEL-hosted conference paper](https://cdn.selinc.com/assets/Literature/Publications/Technical%20Papers/6550_FallbackAlgorithms_BK_20120209_Web.pdf), especially §§1–5 and Table 1. Helper verifies the conference version.

**Who is behind it.** Three Schweitzer Engineering Laboratories protection engineers. Vendor engineering guidance describes algorithms available in its design context; it is not independent validation or a census of installed relay settings.

## Facts

- Channel asymmetry with ping-pong alignment can produce a "fictitious differential signal" (§1, first paper page). As of 2012; original engineering explanation of apparent differential current from phase misalignment. ^f1
- Fallback Mode 1 leaves the differential function "effectively inhibited at all relays" (Table 1, §5.1). As of 2012; specified behavior on detected unavailable/degraded required time, not an observed failure to clear a real fault. ^f2
- Other modes use a standby channel, a slave configuration, or "channel-based alignment mode" when pre-loss symmetry permits (Table 1, Modes 2–4). As of 2012; proposed/configurable behaviors, not a claim that all deployed relays implement them. ^f3

## Views

- Kasztenny, Fischer and Le recommend treating timing sources and distribution as protection equipment, with commissioning, maintenance and alarms comparable to current/voltage/trip paths (§4.2). The choice of fallback trades sensitivity/dependability against avoiding false trips. ^v1

## Summary

Line differential protection needs currents from different terminals aligned to the same instant. It can obtain that alignment through its communication channel; external GPS time is not intrinsic to every 87L scheme. Channel-based alignment assumes sufficiently symmetric propagation delay. Where standing asymmetry exceeds what the operating characteristic can tolerate, an external common clock can preserve sensitivity.

The paper lays out four responses when required external time is detected as absent or unsuitable. The simplest blocks 87L. Another excludes affected channels and relies on whatever alternate channel or master/slave topology remains. More elaborate modes switch to channel-based alignment if measured pre-loss asymmetry is sufficiently small, sometimes with less-sensitive settings, and can withdraw that fallback if the communication route changes.

This explains why signal loss should not automatically be counted as a false trip: correctly signaled loss can remove a protection function instead. Conversely, an undetected corrupt source can create apparent differential current before loss logic acts. Availability of distance/overcurrent backup and coordination of its clearing time are separate system-design questions.

## Key numbers

- Four explicit time-fallback modes (Table 1). The paper discusses tolerable asymmetry of a few milliseconds, conditioned on relay design, settings and sensitivity, not a universal GPS-error threshold (§§1–3).

## Methods and limits

Design analysis with application examples; no attack trial or installed-setting survey. Table 1 was read as labeled mode descriptions, not numeric test data. Historical comments about rare or short-range jamming are 2012 assessments.

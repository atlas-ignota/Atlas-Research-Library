---
type: source
kind: report
title: "μInference: From Minimal Stack to SL5 Weight Enclave"
author: ["Rahate, Samruddhi", "Agrawal, Vansh", "Aceves, Godric", "Cosio, Luis"]
issued: 2026
publisher: "SPAR Research Library"
link: "https://library.sparai.org/reports/inference-from-minimal-stack-to-sl5-weight-enclave-ugdfh1/"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering","Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# μInference: From Minimal Stack to SL5 Weight Enclave

**Provenance.** January 2026 working report, mentored by Luis Cosio; [PDF](https://library.sparai.org/attachments/reports/receCJ7PxRQuGdfh1/inference-from-minimal-stack-to-sl5-weight-enclave-ugdfh1.pdf), [live repository](https://github.com/luiscosio/muInference) and [SPEC](https://github.com/luiscosio/muInference/blob/main/SPEC.md) read. Later repository is a materially different version of this work. No DOI/arXiv found.

**Who is behind it.** SPAR participants and mentor reporting their own prototype. Report warns it may not reflect current views; no independent evaluation.

## Facts
- January prototype used seL4/CAmkES, Buildroot Linux and Rust Candle/NVIDIA GPU; roughly 1.1 million compiled LOC midterm (p.4). Output cap 1–5 KB/s used a "host-side proxy that throttles responses" (p.3). As of January report; original prototype account. ^f1
- Authors state "beyond seL4, most components are not formally verified" (p.6). Same date; original assurance limitation. ^f2
- Live README reports a CPU-only 692-line runtime, stories15M checkpoint and 161 tok/s hosted on Apple Silicon; seL4 target runs in QEMU. "Untested at 7B" (What is not proven). As of October 13 access; original maintainer claims, not independently reproduced. ^f3

## Views
- Authors pursue minimized inference as a route to inspectable assurance. Current README distinguishes partial proofs from unproved functional correctness, information flow and server isolation; no frontier-ready or full SL5 claim is established. ^v1

## Summary
The January report is evidence of a working integration experiment, with explicit limits on its trusted computing base. A verified microkernel hosted a Linux guest and GPU inference; it did not prove the behavior of the guest, driver, firmware or model-serving composition. The egress proxy controlled responses through software. It therefore did not demonstrate a physically immutable bandwidth boundary under compromise of every component outside the kernel.

The live repository changes the execution target. It removes the GPU and Linux path, uses a small CPU inference engine and reports reproducibility across execution environments. Partial machine-checked properties concern allocation, arithmetic, determinism and bounded undefined-behavior checks. The specification leaves complete forward-pass/tokenizer and reference-functional-correctness obligations unresolved. The real-server isolation claims also remain expressly unproved.

Library inference: this is an engineering tradeoff to study, not a single maturity score. A small engine can make proof obligations more tractable, while dropping the accelerator path avoids rather than solves the driver and firmware integration problem. The next useful acceptance target would connect a proved serving function to a real-device access boundary and complete egress policy. Test parity and numerical reproducibility cannot substitute for weight confidentiality. Record the report and live repository together so searches do not turn the older GPU prototype into a current verified frontier-serving appliance. No publicly disclosed delivery budget or elapsed build duration was found.

## Key numbers
- January: ~1.1M compiled LOC; 1–5 KB/s software egress (pp.3–4; f1).
- Live: 692 runtime lines; 15M parameters; 161 hosted tok/s (README; f3).

## Methods and limits
Prototype/code-description comparison; no local build run. Live main is not pinned to a recovered commit. No GPU proof, independent attack result, hardware export cap, per-project cost or frontier-model scale established.

## Report-edition bibliography — 2026-10-13

The full report PDF lists four authors in the order above, including Luis Cosio. This supersedes the landing page's author/mentor distinction for the report edition.

---
type: "source"
kind: "paper"
title: "COVERN: A Logic for Compositional Verification of Information Flow Control"
author: ["Murray, Toby","Sison, Robert","Engelhardt, Kai"]
issued: "2018-04"
publisher: "2018 IEEE European Symposium on Security and Privacy (EuroS&P)"
link: "https://doi.org/10.1109/EuroSP.2018.00010"
doi: "10.1109/eurosp.2018.00010"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# COVERN: A Logic for Compositional Verification of Information Flow Control

**Provenance.** Original open [author PDF](https://covern.org/papers/EuroSP18.pdf); introduction, logic soundness and CDDC application/limitations read through parallel reader, with key passages rechecked. bib verified. This is the seL4 hybrid CDDC source, distinct from the 2016 hardware paper.

**Who is behind it.** Academic information-flow researchers apply their own Isabelle/HOL verification logic to a defence desktop design. Development/proof authors assess their own method; no independent certification body result.

## Facts

- The proof model captures "an early prototype of the CDDC software" (§5.4, PDFp.14). Original 2018 status; it is a model of the seL4-based concurrent design, not a proof of every delivered application binary. ^f1
- Model and proofs total "just over 1,000 lines of Isabelle" (§5.4); the model has about 200 lines in the logic's language. Original 2018 artifact-size account; neither is kernel/application source size or development effort. ^f2
- The implemented shared-memory ring buffer is abstracted to a single-place buffer, and its proof is left for "future work" (§5.4). The model covers only two relative network classifications and excludes later keyboard-hotkey switching. Original 2018 scope statements. ^f3

## Views

- Authors argue compositional reasoning can prove timing-sensitive noninterference of concurrent components with shared data and dynamic classifications (§§2–4), then apply it to the CDDC. Their proof establishes a theorem under the model's assumptions; source-level timing is not a complete microarchitectural timing argument (§6). ^v1

## Summary

COVERN is a logic with a machine-checked soundness argument that makes concurrent information-flow reasoning modular. It associates shared data with security classifications, locks and functional invariants, allowing local component proofs to support an overall confidentiality claim. The CDDC case study illustrates why a user-interface boundary needs dynamic policy reasoning as the active domain changes.

The case study applies to the later hybrid architecture with software on seL4, whereas the 2016 paper describes a simpler hardware model. The seL4 kernel's assurance does not by itself prove the compositor application. The authors therefore verify a design model of its interacting components. Assumptions include correct interpretation of user inputs relative to displayed overlays; the logical timing model is stronger than timing-insensitive flow checking but still abstracts hardware execution.

Several implementation gaps are named rather than hidden: a real ring buffer is simplified, later hotkey switching is excluded, and only two relative network levels are modeled. Roughly200 model lines and just over 1,000 Isabelle lines demonstrate a bounded artifact, not a production certification price or schedule.

## Key numbers

~200 model lines;>1,000 Isabelle lines including proofs (§5.4). Two modeled classifications,2018 case study.

## Methods and limits

Isabelle/HOL formal logic and design-model verification. Source/code-to-model refinement, later features, microarchitecture and certification remain separate.

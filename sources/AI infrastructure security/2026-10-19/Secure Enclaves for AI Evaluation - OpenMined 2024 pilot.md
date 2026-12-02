---
type: source
kind: post
title: "Secure Enclaves for AI Evaluation"
author: ["Trask, Andrew","Yesilyurt, Aziz Berkay","Farkas, Bennett","Ezenwaka, Callis","Popa, Carmen","Buckley, Dave","van der Wel, Eelco","Mosconi, Francesco","Han, Grace","Junior, Ionesio","Bejan, Irina","Mishra, Ishan","Nguyen, Khoa","van der Veen, Koen","Eng, Kyoko","Strahm, Lacey","Graham, Logan","Jay, Madhava","Simtinica, Matei","Kyemenu-Sarsah, Osam","Smith, Peter","S, Rasswanth","Falcon, Ronnie","Wagh, Sameer","Mandala, Sandeep","Gupta, Shubham","Gabriel, Stephen","Ramkumar, Subha","Ahmed, Tauquir","Milea, Teo","Maggio, Valerio","Gorana, Yash","Reza, Zarreen"]
issued: 2024-12-12
publisher: "OpenMined"
link: "https://openmined.org/blog/secure-enclaves-for-ai-evaluation/"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Confidential access and security at external AI evaluators"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Secure Enclaves for AI Evaluation

**Provenance.** Read the original pilot's summary, experiment, results and future work. The current page metadata gives December 12, 2024 and modification December 19; some citations elsewhere say November 20. The byline's malformed “Stephen Gabrie*l” is normalised to Gabriel, corroborated by his byline in the later report. Source cache: e3a9a0cf8af41467.txt.

**Who is behind it.** OpenMined with Anthropic and UK AISI staff; the authors built or sponsored the setup. This is a participant feasibility report, not an independent security certification. Affiliations are marked in the byline.

## Facts

- The sensitive assets were simulated using "GPT-2 as a proxy" and "a 5-row sample of the CAMEL-bio dataset" (Experiment / Infrastructure setup). As of the 2024 pilot; original experiment. It did not transfer or evaluate a secret frontier checkpoint. ^f1
- The setup combined Azure confidential containers, AMD SEV-SNP, an NVIDIA H100 and PySyft; it used "Microsoft Azure’s Remote Attestation services" and NVIDIA attestation (same section). Original architecture description; those services remain trusted dependencies. ^f2
- Co-creation and approval took "28 minutes and 3 seconds", including "1 minute and 11 seconds" for asset transfer, execution and result return (Results). Original single-session timing, not model-only inference overhead. ^f3
- The model architecture was "visible to the external researcher in full" (Future Work / Addressing of model architecture protection). Original limitation; the pilot did not demonstrate architecture confidentiality. ^f4

## Views

- The team sees the main result as a procedural baseline and recommends work on scale, asynchronous governance and architecture protection (Results; Future Work). No quantified probability of model theft or independent attack validation. ^v1

## Summary

This early end-to-end experiment asked whether two organisations could agree on an evaluation and execute it while protecting their assets. Each organisation hosted a PySyft Datasite with real and mock interfaces; a confidential GPU environment executed the approved computation and returned results to the designated recipient. The actual assets in this test were public proxies, GPT-2 and a small sample of a biological benchmark.

Its principal result is operational rather than a speed benchmark. Most of the reported session went to understanding and approving the joint computation. A much smaller interval covered data transfer, execution and return. The authors identify the need for simpler presentation of guarantees, larger workloads, better coordination and protection of proprietary model architecture.

This matters for evaluator access because it makes the difference between a proposed enclave and a cross-organisation workflow concrete. It also sets a clear limit: success with public proxies is not evidence that Anthropic entrusted frontier weights to UK AISI or that secret weights could not leak. The later [[Double Blind Evals - Resolving the Dual Confidentiality Dilemma in AI Safety Auditing]] reports a proprietary Gemini pilot and should be treated as a distinct later experiment.

## Key numbers

- Five benchmark rows; 28m03s total session, 1m11s transfer/execution/return (f1/f3). No denominator of repeated trials or measured confidential-computing inference slowdown.

## Methods and limits

Small participant-operated demonstration with public proxies; no adversarial penetration test. Present-page publication metadata differs from some secondary citations.

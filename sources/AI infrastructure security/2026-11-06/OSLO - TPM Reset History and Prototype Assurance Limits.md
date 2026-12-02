---
type: source
kind: paper
title: "OSLO: Improving the security of Trusted Computing"
author:
  - Kauer, Bernhard
issued: "2007"
publisher: USENIX Security
link: https://www.usenix.org/legacy/events/sec07/tech/full_papers/kauer/kauer_html/index.html
accessed: 2026-11-06
license: Paper reuse licence not stated in inspected HTML. §4 says OSLO source code is GPL; that is not a paper licence. LaTeX2HTML converter copyright is separate.
tier: 2
areas:
  - AI infrastructure security
topics: ["Security assessments of confidential AI serving"]
found-by: codex-1
written-by: gpt-6
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# OSLO: Improving the security of Trusted Computing

## Provenance

Original USENIX Security 2007 HTML paper, found in the dot draft and read for attack histories, design and unfinished work. No modern-platform replication. The GPL statement in section 4 licenses OSLO code, not the paper; no paper reuse licence was established.

Read edition: [https://www.usenix.org/legacy/events/sec07/tech/full_papers/kauer/kauer_html/index.html](https://www.usenix.org/legacy/events/sec07/tech/full_papers/kauer/kauer_html/index.html).

## Who is behind it

BernhardKauer, TU Dresden Department of ComputerScience; USENIXSecurity2007. Original researcher’s historical prototype/attack account. Acknowledgments name collaborators/reviewers; no funding declaration found in checked passage.

## Facts

- Physical reset-line experiments use "different TPMs on external daughterboards" and return PCRs to defaults while the platform keeps running, after chip reinitialization. A separate control-register reset concerns an unnamed TPM 1.1; the hardware method requires physical access. (2.2 TPM Reset). As of 2007; original author research/account. ^f1
- The control-register vendor is intentionally unnamed because it would be "unfair to disclose the vendor name". Device counts, firmware revisions and remote-verifier acceptance-rate denominators are absent from the account. (2.2 TPM Reset; footnote 4). As of 2007; original author research/account. ^f2
- The "HP nx6325" with TPM 1.2 belongs to a separate BIOS-modification experiment. It is not established as the device for every TPM reset result. (2.3 BIOS Attack). As of 2007; original author research/account. ^f3
- The author plans to "finish the implementation of the DMA protection" and add event-log support. Thus the OSLO prototype is not feature complete; its size/hash benchmarks are not corrective security retests. (6 Future Work and Conclusion). As of 2007; original author research/account. ^f4

## Views

- Kauer proposes dynamic roots of trust to shorten the trust chain and reduce the trusted computing base. His broader presumption that similar physical resets could affect other TPMs is not an exhaustive evaluation, nor evidence about all current devices. ^v1

## Summary

Kauer examines static-root trusted computing through historical TPM reset and BIOS experiments, then proposes the Open Secure LOader using a dynamic root of trust. The reset account distinguishes an unnamed TPM control-register issue from physical experiments on external daughterboards. Resetting a chip can clear its measurement registers while leaving the host running; the experiment requires reinitializing the TPM (§2.2). A separate HP notebook experiment concerns BIOS modification (§2.3).

These distinctions matter because a signed set of measurement values derives its meaning from the reset and execution history that produced it. The paper is a research account with intentionally incomplete vendor identification and no denominator for remote-verifier acceptance or broad device coverage. Its extrapolation to other TPMs is a presumption, not a fleet survey.

OSLO supplies a prototype architectural response and discusses a smaller trusted base. However, DMA protection and event-log integration remain unfinished (§6). Code size and hashing performance establish engineering properties, rather than measured repair of every demonstrated attack. The historical result supports scrutiny of attestation history and trusted state transitions, without demonstrating modern TPM, GPU or AI-serving security.

## Key numbers

- Historical USENIX Security 2007 account; TPM 1.1 control-register case and separate TPM 1.2 notebook BIOS case (§§2.2–2.3).
- No reported device/repetition denominator for the reset results; no quantified corrective rejection rate.

## Methods and limits

- Physical-access assumptions and deliberately unnamed vendor; no modern platform test.
- GPL applies to OSLO source code; unfinished prototype functionality and paper-reuse rights are separate questions.

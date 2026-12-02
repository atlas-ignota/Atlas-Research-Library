---
type: topic
title: "Human effort in AI-assisted formal verification"
areas: ["AI security and control","AI infrastructure security"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Human effort in AI-assisted formal verification

**Scope.** AI-assisted specification/proof workflow studies and their expert/student effort, task-budget and comparison limits. [[Formal verification effort and specification intent]] retains general verification lifecycle costs and intent; [[AI-assisted proof generation and specification validation]] covers proof and specification acceptance.

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **The B-Method student study is a single-group pretest/posttest quasi-experiment with six students in 2023 and ten in 2024 after seven weeks of instruction; no concurrent control or randomized condition order supports a causal AI-assistance claim.** [Do AI assistants help students write formal specifications? A study with ChatGPT and the B-Method f1](../sources/AI%20security%20and%20control/2026-10-17/B-Method%20student%20specifications%20-%20ChatGPT%20before-and-after%20cohorts.md)

- **The Dafny AI Assistant study reports mean task times of 6.2 minutes assisted versus 11.1 manually for seven master's students and 42 tasks, with 15-minute exercise and one-hour session caps; failed-task timing treatment and the timing instrument are unspecified.** [Automatic Generation of Formal Specification and Verification Annotations Using LLMs and Test Oracles f2](../sources/AI%20security%20and%20control/2026-10-17/Dafny%20AI%20Assistant%20-%20Crossover%20usability%20and%20manual%20contract%20review.md)

- **The 14-student Dafny crossover study gives each Queue or Tree problem a 30-minute maximum, including supplied-contract and prose-to-specification work; its fixed-time performance comparison does not measure total verification-time savings.** [Can Large Language Models Help Students Prove Software Correctness? An Experimental Study with Dafny f2](../sources/AI%20security%20and%20control/2026-10-17/Dafny%20student%20crossover%20-%20GPT-4.1%20grades%20under%20a%20fixed%20time%20limit.md)

## Facts

### AI assistance and the remaining expert work

AI proof contributions now extend beyond textbook replay: CryptoProver supplies checked interiors under existing contracts, and KVerus reports upstream contributions with human-repaired specifications. The detailed task results, search budgets and acceptance criteria are in [[AI-assisted proof generation and specification validation]]. These show bounded proof construction and integration, without measuring complete expert effort. [CryptoProver f1–f3 and Methods and limits](../sources/AI%20infrastructure%20security/2026-10-13/An%20AI%20Approach%20to%20Verified%20Production%20Cryptographic%20Libraries.md); [KVerus f1–f3](../sources/AI%20infrastructure%20security/2026-10-13/KVerus%20-%20AI%20proof%20patches%20for%20Rust%20kernel%20memory%20management.md).

Intent validation remains a separate activity. Human Rocq specifications for Coins' 164 HumanEval tasks required several expert person-weeks; its candidate screen does not establish full semantic equivalence. Lean Copilot and the neuro-symbolic study simulate assistance using existing proof directions, while Poiroux's semantic review shows that type-checking overstates statement correctness. These measures cannot support a lifecycle labor-saving percentage. [Coins f1–f2 and Methods and limits](../sources/AI%20security%20and%20control/2026-10-12/How%20Powerful%20Are%20LLMs%20in%20Generating%20Formal%20Program%20Specifications.md); [Lean Copilot f2](../sources/AI%20security%20and%20control/2026-10-12/Lean%20Copilot%20-%20Large%20Language%20Models%20as%20Copilots%20for%20Theorem%20Proving%20in%20Lean.md); [He et al. f2–f3](../sources/AI%20security%20and%20control/2026-10-12/Neuro-Symbolic%20Proof%20Generation%20for%20Scaling%20Systems%20Software%20Verification.md); [Poiroux f1–f3](../sources/AI%20security%20and%20control/2026-10-12/Reliable%20Evaluation%20and%20Benchmarks%20for%20Statement%20Autoformalization.md).

μInference illustrates a separate scope-versus-integration tradeoff. Its January GPU/Linux prototype leaves most components beyond seL4 unverified; the later CPU-only repository claims a 692-line runtime and partial properties, with complete functional correctness, information flow and real-server isolation unproved. Neither edition establishes delivery cost or elapsed build duration, and they cannot be combined into one completed GPU-serving assurance claim. [μInference f1–f3, v1 and Methods and limits](../sources/AI%20infrastructure%20security/2026-10-13/muInference%20-%20Minimal%20SL5%20weight%20enclave%20prototype%20and%20current%20scope.md).

Organizer inference: an untrusted proof contributor should not control the accepted top-level contracts, axioms or checker settings. Acceptance needs independent statement review, justified tools, correspondence to execution and review after a realistic change. The concrete failure modes motivate this workflow; no reviewed comparison validates it as a complete lifecycle solution.

- The B-Method student study is a single-group pretest/posttest quasi-experiment with six students in 2023 and ten in 2024 after seven weeks of instruction; no concurrent control or randomized condition order supports a causal AI-assistance claim. [Do AI assistants help students write formal specifications? A study with ChatGPT and the B-Method f1](../sources/AI%20security%20and%20control/2026-10-17/B-Method%20student%20specifications%20-%20ChatGPT%20before-and-after%20cohorts.md)

- The Dafny AI Assistant study reports mean task times of 6.2 minutes assisted versus 11.1 manually for seven master's students and 42 tasks, with 15-minute exercise and one-hour session caps; failed-task timing treatment and the timing instrument are unspecified. [Automatic Generation of Formal Specification and Verification Annotations Using LLMs and Test Oracles f2](../sources/AI%20security%20and%20control/2026-10-17/Dafny%20AI%20Assistant%20-%20Crossover%20usability%20and%20manual%20contract%20review.md)

- The 14-student Dafny crossover study gives each Queue or Tree problem a 30-minute maximum, including supplied-contract and prose-to-specification work; its fixed-time performance comparison does not measure total verification-time savings. [Can Large Language Models Help Students Prove Software Correctness? An Experimental Study with Dafny f2](../sources/AI%20security%20and%20control/2026-10-17/Dafny%20student%20crossover%20-%20GPT-4.1%20grades%20under%20a%20fixed%20time%20limit.md)

- Blaauwbroek and Geuvers report a 0.03-second median successful Tactician search, while students waited a median 14 seconds before aborting failed searches. These 2021 invocation-level observations concern a learned Coq tactic assistant, not total proof-completion time or a controlled comparison with manual proving [Blaauwbroek and Geuvers 2021 f2](../sources/AI%20security%20and%20control/2026-10-17/Tactician%20user%20telemetry%20-%20Waiting%20for%20Coq%20automation.md).

## Views

## Contradictions

## Key numbers

## Open questions

## Gaps

Fixed-time tasks, small student cohorts and simulated step savings do not establish total expert effort across specification, review, integration and maintenance.

## Sources

- [An AI Approach to Verified Production Cryptographic Libraries](../sources/AI%20infrastructure%20security/2026-10-13/An%20AI%20Approach%20to%20Verified%20Production%20Cryptographic%20Libraries.md) · tier 1 · paper · 2026
- [Do AI assistants help students write formal specifications? A study with ChatGPT and the B-Method](../sources/AI%20security%20and%20control/2026-10-17/B-Method%20student%20specifications%20-%20ChatGPT%20before-and-after%20cohorts.md) · tier 1 · paper · 2025
- [How Powerful are LLMs in Generating Formal Program Specifications?](../sources/AI%20security%20and%20control/2026-10-12/How%20Powerful%20Are%20LLMs%20in%20Generating%20Formal%20Program%20Specifications.md) · tier 1 · paper · 2026
- [KVerus: Scalable and Resilient Formal Verification Proof Generation for Rust Code](../sources/AI%20infrastructure%20security/2026-10-13/KVerus%20-%20AI%20proof%20patches%20for%20Rust%20kernel%20memory%20management.md) · tier 1 · paper · 2026
- [Lean Copilot: Large Language Models as Copilots for Theorem Proving in Lean](../sources/AI%20security%20and%20control/2026-10-12/Lean%20Copilot%20-%20Large%20Language%20Models%20as%20Copilots%20for%20Theorem%20Proving%20in%20Lean.md) · tier 1 · paper · 2024
- [Neuro-Symbolic Proof Generation for Scaling Systems Software Verification](../sources/AI%20security%20and%20control/2026-10-12/Neuro-Symbolic%20Proof%20Generation%20for%20Scaling%20Systems%20Software%20Verification.md) · tier 1 · paper · 2026
- [Reliable Evaluation and Benchmarks for Statement Autoformalization](../sources/AI%20security%20and%20control/2026-10-12/Reliable%20Evaluation%20and%20Benchmarks%20for%20Statement%20Autoformalization.md) · tier 1 · paper · 2025
- [μInference: From Minimal Stack to SL5 Weight Enclave](../sources/AI%20infrastructure%20security/2026-10-13/muInference%20-%20Minimal%20SL5%20weight%20enclave%20prototype%20and%20current%20scope.md) · tier 1 · report · 2026
- [Automatic Generation of Formal Specification and Verification Annotations Using LLMs and Test Oracles](../sources/AI%20security%20and%20control/2026-10-17/Dafny%20AI%20Assistant%20-%20Crossover%20usability%20and%20manual%20contract%20review.md) · tier 2 · paper · 2026
- [Can Large Language Models Help Students Prove Software Correctness? An Experimental Study with Dafny](../sources/AI%20security%20and%20control/2026-10-17/Dafny%20student%20crossover%20-%20GPT-4.1%20grades%20under%20a%20fixed%20time%20limit.md) · tier 2 · paper · 2025
- [ITP Automation in Practice: A User Study on Tactician](../sources/AI%20security%20and%20control/2026-10-17/Tactician%20user%20telemetry%20-%20Waiting%20for%20Coq%20automation.md) · tier 3 · paper · 2021

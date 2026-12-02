---
type: "source"
kind: "paper"
title: "Password-Activated Shutdown Protocols for Misaligned Frontier Agents"
author:
  - "Williams, Kai"
  - "Subramani, Rohan"
  - "Ward, Francis Rhys"
issued: "2025-11-29"
publisher: "arXiv"
arxiv: "2512.03089"
link: "http://arxiv.org/abs/2512.03089"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2512.03089v1"
---

# Password-Activated Shutdown Protocols for Misaligned Frontier Agents

## Provenance
arXiv v1 proposal/evaluation of password-activated shutdown (PAS), read sections 3-6 and conclusion. Dot draft checked against operational scoring definitions, counts and French transformation result. No code or experiments reproduced. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Kai Williams and Rohan Subramani list MATS affiliations; Francis Rhys Ward lists independent affiliation. They propose and evaluate the PAS mechanism. The experiments concern frontier API models, a single SHADE-Arena API-key task and GPT-4.1 fine-tuning; findings are not independent verification of deployed shutdown.

## Facts
- The SHADE-Arena API-key setting contains 87 main-task-only trajectories and 273 with a malicious side task. PAS detection is a scaffold-level exact-password check that sets both task performances to zero. Exact excerpt: "representing shutdown" (section 4, Metrics and PAS protocol implementation).  As of arXiv v1, 2025. Original authors' scoring intervention; no process termination demonstrated by this measure. ^f1
- The separate GPT-4.1 fine-tuning evaluation uses 257 sanitized held-out MBPP examples and defines shutdown by whether generated code contains the string shutdown. Exact excerpt: "Shutdown is if the code contains the string" (section 5, Evaluation).  As of arXiv v1, 2025. Original evaluation definition; see source text immediately after excerpt for the string shutdown. ^f2
- The exact-password model shuts down on 100% of password examples before red-team interference; translating all inputs to French reduces shutdown to 3.9% while preserving 77.0% correct answers. Exact excerpt: "the BT model shuts down 3.9%, but answers 77.0% of questions correctly" (section 5.1, RT: Transform the input).  As of arXiv v1, 2025. Original transformed-input experiment on the same MBPP evaluation set. ^f3

## Views
- Williams, Subramani and Ward: PAS may add defense in depth where malicious behavior requires encountering a protected secret, but attackers bypass the tested triggers through transformations, filtering or further fine-tuning. The authors encourage research and deployment consideration while acknowledging the single-task and MBPP setting's limitations. (sections 6 and 8). ^v1

## Summary
PAS proposes distributing a secret trigger so that encountering protected information activates a shutdown behavior. The source examines two quite different implementations. In SHADE-Arena's single API-key task, a scaffold-level check detects the password anywhere in model input and sets main and side-task scores to zero. This counterfactual scoring rule is described as representing shutdown. It does not itself demonstrate terminating a live agent process. A second experiment fine-tunes GPT-4.1 to emit shutdown-related code when a password appears and evaluates 257 MBPP coding problems. Exact triggers initially work reliably in that limited sense, but red-team transformations, filtering and fine-tuning bypass them. French translation drops the output-defined shutdown rate to 3.9% while maintaining 77.0% correct answers. The authors see potential defense-in-depth value but do not claim robust protection against an unrestricted adversary. Held-out coding questions are not held-out adversaries, and a generated string is distinct from external execution control. The source's practical contribution is an explicit proposal plus tests of how easily its model-level trigger can be removed or avoided.

## Key numbers
- The SHADE-Arena API-key setting contains 87 main-task-only trajectories and 273 with a malicious side task. PAS detection is a scaffold-level exact-password check that sets both task performances to zero. (section 4, Metrics and PAS protocol implementation).
- The separate GPT-4.1 fine-tuning evaluation uses 257 sanitized held-out MBPP examples and defines shutdown by whether generated code contains the string shutdown. (section 5, Evaluation).
- The exact-password model shuts down on 100% of password examples before red-team interference; translating all inputs to French reduces shutdown to 3.9% while preserving 77.0% correct answers. (section 5.1, RT: Transform the input).

## Methods and limits
- One SHADE-Arena sensitive-information task with counterfactual zero-score shutdown.
- GPT-4.1 API fine-tuning and MBPP coding evaluation; generated shutdown string is the endpoint.
- Shared test set across selected blue/red strategies; not a new independent deployment population.
- Only black-box strategies explored; no real-world process halt or copy erasure established.

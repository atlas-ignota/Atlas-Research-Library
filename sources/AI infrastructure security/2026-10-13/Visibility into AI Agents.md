---
type: "source"
kind: "paper"
title: "Visibility into AI Agents"
author: ["Chan, Alan", "Ezell, Carson", "Kaufmann, Max", "Wei, Kevin", "Hammond, Lewis", "Bradley, Herbie", "Bluemke, Emma", "Rajkumar, Nitarshan", "Krueger, David", "Kolt, Noam", "Heim, Lennart", "Anderljung, Markus"]
issued: 2024-06-03
publisher: "The 2024 ACM Conference on Fairness, Accountability, and Transparency"
link: "http://dx.doi.org/10.1145/3630106.3658948"
doi: "10.1145/3630106.3658948"
arxiv: "2401.13138"
accessed: "2026-10-13"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI deployments outside operator control", "Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3630106.3658948"
oa-version: "publishedVersion"
---

# Visibility into AI Agents

**Provenance.** Parallel reader read [v6 HTML](https://arxiv.org/html/2401.13138v6) and PDF, emphasizing identifiers, deployment coverage and trade-offs; parent wrote the note. First submitted January 23, revised May 17, 2024; FAccT conference June 3–6. Tool metadata only; bib/retraction checks pending.

**Who is behind it.** GovAI, Mila, Harvard, Oxford, Cambridge, Toronto and Cooperative AI Foundation researchers in governance, law and AI. The source advocates visibility but considers institutional trade-offs; no universal enforcement deployment is evaluated.

## Facts
- The work analyzes identifiers, real-time monitoring and activity logs; its assurance boundary is "not by itself sufficient" (§5, PDF p.10). Original framework, as of May 17, 2024. ^f1

## Views
- Chan et al. argue "Unique identifiers for each AI agent could facilitate accountability" (§3.1, p.5), with cards connecting developers, deployers, users and compute providers. ^v1
- They warn human-mimicking agents "could circumvent APIs" (§4.2, p.9). They also anticipate stolen/forged human IDs, self-hosted exclusion, power concentration and privacy costs; propose limited-risk coverage and voluntary experimentation. These are assessments, not observed population rates. ^v2

## Summary
The paper treats visibility as a combination of identifying participants, observing behavior and preserving evidence. Service and compute gateways could extend coverage to decentralized agents, but incomplete participation and human-mimicking access remain obstacles.

**Lane interpretation.** An operator may be named while the agent's actions remain opaque; extensive logs may exist while nobody can intervene. This framework helps separate those two failures. A candidate end state should specify the actor who receives evidence, the decisions that evidence enables, and the operator's capacity to terminate or limit activity.

The accountability record should also distinguish model developer, hosting provider, application deployer and end user. Their responsibilities differ, and listing all of them without a defined duty could obscure who must respond. A monitoring system that covers one role may miss an agent assembled across several services.

A policy that excludes unsupported languages or self-hosted tools could increase concentration while leaving malicious browser-like traffic unobserved. Those are evaluation concerns suggested by the paper, not a measured failure of a deployed scheme. Linking identity to intervention and evidentiary access is the practical next step after identifier issuance.

## Key numbers
- Three visibility-measure categories (abstract and framework).
- No measured universal-attribution coverage or current-operator classifier.

## Methods and limits
Conceptual governance analysis. Evasion examples and exclusion concerns are mechanisms, not benchmark findings. Full text wanted.

## Other versions
[FAccT 2024 proceedings PDF](https://facctconference.org/static/papers24/facct24-63.pdf); ACM DOI above. ArXiv DOI 10.48550/arXiv.2401.13138. Same work.

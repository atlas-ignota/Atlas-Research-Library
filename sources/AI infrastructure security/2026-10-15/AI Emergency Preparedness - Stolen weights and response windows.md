---
type: source
kind: paper
title: "AI Emergency Preparedness: Examining the federal government's ability to detect and respond to AI-related national security threats"
author: ["Wasil, Akash R.", "Smith, Everett", "Katzke, Corin", "Bullock, Justin"]
issued: 2024-07-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2407.17347"
arxiv: "2407.17347"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Government direction of technology-company decisions"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Emergency Preparedness

**Provenance.** Convergence Analysis scenario paper, found through searches for stolen weights and catastrophic outcomes. Read the argument and scenarios, §§1–10, in arXiv v2 (27 July 2024), 26 PDF pages including references; references were searched rather than audited comprehensively. `bib` verified the work and first-publication date; the PDF supplies Wasil's middle initial. Other versions: [Convergence page](https://www.convergenceanalysis.org/research/ai-emergency-preparedness-examining-the-federal-government-s-ability-to-detect-and-respond-to-ai-related-national-security-threats) dates its posting 11 July and cites [SSRN 4884541](https://ssrn.com/abstract=4884541), dated 3 July. Those editions were not compared line by line.

**Who is behind it.** The PDF lists Wasil at Georgetown University, Smith as independent, Katzke at Convergence Analysis, and Bullock at Convergence Analysis and the University of Washington. This is preparedness advocacy using constructed scenarios, not an incident investigation, deployment experiment, or calibrated forecast. No funding disclosure was found in the read text. Its argument deliberately treats plausibility as sufficient reason to prepare; it does not estimate the probabilities of its assumed capabilities or outcomes.

## Facts

- The authors explicitly say their scenarios are "merely illustrative" (§2 footnote 1, p.4). As of July 2024; original description of their method, not evidence that a theft or catastrophe occurred. ^f1
- The loss-of-control story assumes an interval "from a few days to a few months" between its accelerated research phase and surpassing top human scientists (§4.2.2, p.8). As of July 2024; an original scenario assumption, not measured thief setup time. ^f2
- Its biological scenario assumes a cheap safeguard bypass is discovered "Within a few months" after public release (§6.2.2, p.15). As of July 2024; original hypothetical timing for method discovery after an intentional release, not a lower bound on malicious adaptation after theft. ^f3
- The proposed immediate response is headed "within the ﬁrst 48 hours" (§4.4, p.10). As of July 2024; original recommendation after warning signs are detected, not a claim that government action currently takes 48 hours or that thieves require that long. ^f4

## Views

- Wasil and colleagues trace two distinct branches from a foreign state stealing a model capable of accelerating AI R&D: unsafe use to create stronger AI can cause loss of control; even successful control could enable "advanced kinetic and cyber attacks on other countries" (§5.2.2, p.13). They posit that theft interrupts a developer's planned safety pause. Confidence is unquantified; the paper supplies a causal scenario rather than evidence of an ongoing state programme. ^v1
- Their separate open-weight biological scenario combines removal of safeguards with an assumed model already capable of materially lowering expertise and resource barriers (§§6.1–6.2, pp.14–15). It does not demonstrate that a stolen contemporary model has those capabilities or that information alone completes a biological attack. The misuse mechanism transfers to stolen weights by inference, while the paper itself keeps this release scenario separate from its state-theft scenario. ^v2
- They argue prevention deserves priority because proliferated weights "cannot be “unreleased,”" (§5.4, p.13), potentially requiring coordination among all possessors. They recommend securing weights before dangerous capabilities emerge and preparing agency roles in advance (§9, pp.20–21). No probability or quantified effectiveness is supplied. ^v3

## Summary

The paper explains why weight theft can change the feasible response, rather than merely transfer intellectual property. In its state-theft scenario, the original developer recognizes that stronger AI capabilities have outpaced available safeguards and seeks a pause. A foreign actor steals the model and resumes development. This defeats the original developer's restraint even if that restraint was sincere. The thief might lose control of more capable successors, or retain control and use the resulting capabilities for military coercion and attack.

Its biological scenario illustrates a different route: once weights are public, a later adaptation can bypass precautions assessed at release. The claimed disaster requires both capable underlying models and successful real-world misuse. The authors assume these conditions for planning purposes; they do not measure biological uplift or an operational attack chain. Additional sketches cover accelerated military research, intelligence services, arms racing and instability around nuclear deterrence.

The timing passages answer different questions. Days to months concerns an assumed intelligence explosion after automated research is underway. Months concerns discovering a safeguard bypass after intentional publication. Forty-eight hours is a proposed government response target after warning signs. None estimates the delay between a thief receiving a checkpoint and producing its first useful inference. The paper therefore supports preparing before proliferation, but cannot by itself set an incident-response deadline for a specific stolen model.

## Key numbers

- Few days to few months: assumed research escalation, §4.2.2 p.8; f2.
- Few months: assumed post-release discovery of a safeguard bypass, §6.2.2 p.15; f3.
- First 48 hours: proposed immediate government response, §4.4 p.10; f4.
- No measured theft-to-inference time, required inference cluster, probability of catastrophe, or costed thief deployment plan is supplied.

## Methods and limits

- Qualitative scenario analysis with explicit assumptions about automated AI R&D, agency, control and dangerous capabilities (§§2–3). These are conditions of the stories, not findings about available models.
- Government authorities and policy arrangements describe the 2024 setting and proposed futures; they were not checked as statements of current law.
- The paper quotes RAND's argument that weights embody costly training inputs (§5 footnote 10). RAND's original scope discussion was also read this session: architecture and inference compute remain prerequisites; neither paper provides an elapsed deployment measurement.
- Distinguish an owner's inability to recall every copy from proof that an international response coalition cannot stop a particular deployment.

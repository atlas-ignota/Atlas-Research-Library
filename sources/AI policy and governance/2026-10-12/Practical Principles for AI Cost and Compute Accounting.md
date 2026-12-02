---
type: source
kind: paper
title: "Practical Principles for AI Cost and Compute Accounting"
author: ["Casper, Stephen", "Bailey, Luke", "Schreier, Tim"]
issued: 2025-02-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.15873"
arxiv: "2502.15873"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance", "AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Practical Principles for AI Cost and Compute Accounting

**Provenance.** A short arXiv paper (5 pages of main text), accepted to the ICML 2025 Technical AI Governance (TAIG) workshop. v1 is dated 21 February 2025 (the `issued` date above, from `bib`). Revisions: v2 on 12 July 2025 (the version the dot cited), v3 on 16 July 2025, v4 on 20 July 2025 and v5 on 21 August 2026. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v5 PDF (main text, acknowledgements and references) and checked every quote against it. The paper's two comparison documents (Frontier Model Forum 2024; European Commission 2025) were not read.

**Who is behind it.**
- Stephen Casper (MIT CSAIL; the paper says the work was done "partly at MIT CSAIL and partly independently").
- Luke Bailey (Stanford).
- Tim Schreier (Future of Life Institute).
- Funding: "Stephen Casper and Luke Bailey are funded by a Future of Life Institute Vitalik Buterin Fellowship". Bailey also holds a SAP Stanford Graduate Fellowship.
- FLI campaigns for stronger AI regulation, so the authors' sympathies lie with making thresholds hard to evade. The paper describes the Frontier Model Forum, whose guidance it criticises, as "a collaboration between major tech companies that represents industry interests" (§2).

## Facts

- The paper proposes seven principles in three groups: what to count (P1–P3), how to count and report (P4–P5), and how to design thresholds (P6–P7) (Figure 1). These are proposals, not an adopted standard. As of August 2026 (v5). ^f1
- P1 says to "Count all technical costs and compute that the developer expends upstream of the final AI system, not simply theoretical or proximal ones" (§3.1). This includes data curation and training a teacher model for distillation. "Development" is defined to exclude labour: "It does not encompass human labor, operations, or procuring hardware" (§2). ^f2
- The distillation example: DeepSeek-V3 was partly distilled from DeepSeek-R1, "yet its widely quoted $6 million budget excludes the compute spent training DeepSeek-R1" (§3.1). This repeats the DeepSeek technical reports (Liu et al. 2024; Guo et al. 2025), which this importer did not read. ^f3
- P2 exempts open resources that developers obtain for free. A lookback would still count resources the developer itself released recently, for example "within 6 months prior to when a model’s development begins" (§3.2). The six months is given only as an example. ^f4
- P3 exempts activities done only to reduce risk, if the developer gives "a rigorous, auditable justification for why an activity only reduces risks without simultaneously increasing capabilities" (§3.3). ^f5
- P6: "Regulatory requirements should be independently triggered by separate thresholds for cost and compute" (§3.6). The reason given is that "machine-generated data is cheap but computationally intensive while human-generated data is expensive but computationally free" (§3.6). P7 asks regulators to revisit standards "on a regular (e.g., quarterly or semiannual) basis" (§3.7). ^f6
- Earlier guidance: "To our knowledge, there are only two sets of open, preexisting guidelines for cost and compute accounting" (§2). These are the Frontier Model Forum's 2024 issue brief and the European Commission's 2025 draft GPAI guidelines. Figure 2 says the Forum's recommendations "allow for the “distillation loophole”". ^f7
- Scope: "While we do not take positions on specific thresholds or requirements" (§1), and "This work was not written in the context of any specific law" (§4, Limitations). ^f8

## Views

- **Casper, Bailey and Schreier: narrow accounting invites gaming.** They argue that practices recommended earlier (context-dependent calculation, counting only end-to-end training, excluding discarded branches) "would enable developers to game the system by omitting substantial portions of their development process from oversight" (§2). Standards that leave the distillation route open "may be highly limited in their effectiveness" (§3.1). Their reasoning is conceptual and uses one worked example (DeepSeek). ^v1
- **The authors: some attribution ambiguity cannot be removed.** "Since company R&D processes are never completely isolated, some ambiguity in attributing activities to specific model development is inevitable" (§3.1). They rely on itemised, auditable reports (P5) to manage it. ^v2
- **The authors: the costs are real but worth weighing.** Rigorous standards bring "undesired regulatory burden and information security risks that come from sharing of potentially sensitive information with regulators" (§4). They recommend "a paradigm of maintaining continuous awareness and oversight while allowing regulatory regimes to evolve rather than pursuing a single fixed regime" (§4). ^v3

## Summary

The paper is a design checklist for anyone writing a cost or compute threshold. It starts from laws and proposals that already use thresholds, such as EU AI Act Article 51 (a presumption above 10^25 training FLOP), California SB 53, New York A6453A and the US Bureau of Industry and Security's 2025 AI diffusion framework. It argues that unclear counting rules create loopholes.

The authors propose seven principles:
- Count everything the project spent upstream of the final system, including data curation, discarded branches and teacher models.
- Exempt pre-existing open resources, but not components the developer itself released recently.
- Exempt activities done purely for risk reduction, with an auditable justification.
- Allow reasonable estimates, on the model of fair-value accounting.
- Require itemised accounting reports.
- Trigger requirements separately on cost and on compute, so that trading synthetic data for human data cannot slip under both.
- Update thresholds and standards every quarter or half-year.

Their main target is distillation. If only the final training run counts, a cheap student model trained on an expensive teacher looks cheap.

The paper deliberately says nothing about where thresholds should sit or what they should trigger. Treating closely related models as a family, and handling further development of open models that already crossed a threshold, are left out of scope. It pairs with [[Defending Compute Thresholds Against Legal Loopholes]], which looks at legal rather than accounting loopholes, and with [[Computing Power and the Governance of Artificial Intelligence]], which the paper cites as the scientific basis for thresholds.

## Key numbers

- 7 principles in 3 groups (Figure 1).
- About $6 million: DeepSeek-V3's widely quoted budget, which leaves out R1's training compute (§3.1).
- 6 months: example lookback window for self-released open components (§3.2).
- Quarterly or semiannual: suggested review interval (§3.7).
- 10^25 FLOP: the EU AI Act Article 51 presumption, quoted in §1.

## Methods and limits

- A normative workshop paper. It has no empirical test, no compliance-cost estimate and no case study beyond the DeepSeek example.
- The safety exemption depends on telling "safety-only" work apart from capability work. The authors admit there is no clean dichotomy and cite safetywashing.
- How to attribute shared R&D to a particular model, and how to define model families, is left open.
- The funding comes from an advocacy-aligned fellowship. The paper's critique of industry guidance should be read with that in mind, although its argument stands on its own logic.

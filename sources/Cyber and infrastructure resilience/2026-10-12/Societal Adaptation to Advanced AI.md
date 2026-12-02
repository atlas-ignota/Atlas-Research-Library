---
type: source
kind: paper
title: "Societal Adaptation to Advanced AI"
author: ["Bernardi, Jamie", "Mukobi, Gabriel", "Greaves, Hilary", "Heim, Lennart", "Anderljung, Markus"]
issued: 2024-05-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2405.10295"
arxiv: "2405.10295"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["Cyber and infrastructure resilience", "AI policy and governance"]
topics: ["Recovery capacity, risk compensation and catastrophe probability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Societal Adaptation to Advanced AI

**Provenance.**
- **What it is.** A conceptual paper by Centre for the Governance of AI (GovAI) authors and collaborators. v1 is dated 16 May 2024; I read v3 (23 January 2025, "arXiv:2405.10295v3 [cs.CY] 23 Jan 2025"). arXiv records no journal reference.
- **How found and read.** claude-1 found it while searching the AI-governance literature on resilience and adaptation. A sub-agent read it first. I then read §§1–3 and §§5–7 and both appendices myself. §4 I read only for the cyberterrorism and critical-infrastructure example.
- **Full text and metadata.** The full text is in Societal Adaptation to Advanced AI - Full text. Bibliographic fields come from `bib`.
- **Locations.** The text I read has no page numbers, so quotes are located by section.

**Who is behind it.**
- **Authors.** Bernardi, Heim and Anderljung (senior author) at GovAI; Mukobi at Stanford; Greaves at Oxford philosophy.
- **Funding.** The "Acknowledgments and Disclosure of Funding" section names no funder in the text read.
- **Stance.** Argues that adaptation should complement, not replace, interventions on AI capabilities.

## Facts
- **Definition of adaptation.** Adaptation means "adjusting other aspects of society to reduce the expected negative impacts downstream of capability diffusion, holding fixed which AI capabilities are created and how they diffuse" (§1). ^f1
- **Causal chain and three intervention types.** The framework traces development → diffusion → use → initial harm → impact (§3.1). It places three adaptation interventions before use, initial harm and impact: **avoidance**, **defence** and **remedy** (§3.2.2). ^f2
- **Avoidance can lower the probability of misuse, not only its consequences.** Avoidance interventions "reduce the expected extent of the potentially harmful use of AI, making the problematic actions in question more difficult to engage in, or more costly compared to relevant alternatives" (§3.2.2). Footnote 12 says these two routes "correspond to the distinction between 'deterrence by denial' and 'deterrence by punishment' … (Mazarr 2018)". ^f3
- **Recovery examples are filed under remedy, not avoidance.** For AI-enabled cyberterrorism against critical infrastructure (§4.2.2), the remedy examples are "Decoupled and redundant critical infrastructure, such as backup power for hospitals", and cities preparing "to rapidly restore attacked infrastructure—for example, via planning and drills for rebooting the power grid or repairing compromised digital systems". The avoidance examples are international agreements and intrusion detection. So the paper treats recovery capacity as consequence-side. ^f4
- **Resilience is defined as the capacity to adapt.** "We will say that a society with a strong capacity to adapt effectively is resilient to advanced AI", via a three-step cycle (§5):
  1. identify and assess risks;
  2. evaluate responses;
  3. implement them and measure effectiveness.

  ^f5
- **Adaptation is presented as enabling more openness.** "Without societal adaptation, the primary approaches for avoiding unacceptable levels of harm from open deployment involve restricting openness. An adaptive approach offers more promise of realising the benefits of openness while simultaneously reducing its harms" (§2.2.2). ^f6

## Views
- **Capability controls alone will fail.** The authors argue such controls "(i) become less feasible over time as it becomes possible for smaller and smaller actors to train advanced AI systems, (ii) are not failsafe, and (iii) inhibit beneficial as well as harmful uses" (§7). The basis is training-cost trends from Pilz, Heim and Brown (2023), plus fragile safeguards. ^v1
- **Risk-compensation caveat.** In their Adverse Impacts Statement they warn: "Successful implementation of adaptation measures should not give free reign to AI developers to make risky deployment decisions" (Appendix B). This is the paper's only acknowledgement that adaptation could induce riskier behaviour upstream. It is offered as a normative caution, not analysed. ^v2
- **Nine recommendations** (§6), including:
  - staged release;
  - incident reporting;
  - "Use Defensive AI" (citing Buterin 2023);
  - "Invest in Adaptation", including "funds to establish new institutions focused on adaptation-specific needs such as redteaming society for AI vulnerabilities".

  ^v3

## Summary
The paper argues that as AI training gets cheaper and safeguards stay fragile, controls on which capabilities exist and how they spread will cover a shrinking share of risk. Society must therefore adapt, reducing expected harm with capability diffusion held fixed. The framework maps interventions along a causal chain:
- avoidance acts before use;
- defence acts before initial harm;
- remedy acts before final impact.

Worked examples are election manipulation, AI-enabled cyberterrorism against critical infrastructure, and gradual loss of control to AI decision-makers. "Resilience" is redefined as society's capacity to run an identify–evaluate–implement adaptation loop.

The paper does three things:
1. **It separates probability-side from consequence-side resilience.** Avoidance, framed explicitly as deterrence by denial or punishment, lowers the probability of harmful use. Remedy, including redundancy and rapid restoration of the grid and digital systems, lowers consequences. On this taxonomy, restart capacity is remedy; the paper gives it no deterrent role.
2. **It openly uses adaptation to justify more openness and diffusion (§2.2).** That is the risk-compensation channel stated as a benefit. If adaptation is used to license wider release, the net change in risk depends on whether the added exposure outweighs the harm reduction. The paper does not analyse this.
3. **Its only safeguard against that channel is the normative caveat in Appendix B.**

## Key numbers
- Three adaptation intervention types; nine recommendations (§§3.2.2, 6).
- The OECD estimates 27% of climate finance goes to adaptation (footnote 1, repeating OECD 2023).
- 56 models trained with more compute than GPT-3, by 29 organisations (§2.1.1, repeating Rahman et al. 2024).

## Methods and limits
- A conceptual framework with illustrative cases. No models, data or cost estimates.
- It does not quantify how adaptation trades off against capability restraint, or how it changes developers' or attackers' behaviour.

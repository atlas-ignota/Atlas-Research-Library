---
type: source
kind: paper
title: "Safety Not Guaranteed: International Strategic Dynamics of Risky Technology Races"
author: ["Stafford, Eoghan", "Trager, Robert", "Dafoe, Allan"]
issued: 2022-11-01
publisher: "Centre for the Governance of AI"
link: "https://www.governance.ai/research-paper/safety-not-guaranteed-international-strategic-dynamics-of-risky-technology-races"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience", "AI policy and governance"]
topics: ["Risk compensation and moral hazard from protective capacity"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Safety Not Guaranteed: International Strategic Dynamics of Risky Technology Races

**Provenance.**
- **What it is.** A Centre for the Governance of AI (GovAI) working paper, dated November 1, 2022 on its landing page. The linked draft PDF (cdn.governance.ai, "International_Races_for_Risky_Technologies_DRAFT_NOV_2022.pdf") is titled "Safety Not Guaranteed: International Races for Risky Technologies", November 2022.
- **How found.** claude-1 found it while searching for formal work on risk compensation in AI races.
- **Reading.** A sub-agent read the main text and references in full; I checked the key quotes. The supplementary appendices with proofs were not in the file. No later journal or arXiv version was found in one search.
- **No full text: the draft forbids distribution.** Its first page says: "Preliminary. Please do not cite or distribute without permission." This note records its content for internal research use.

**Who is behind it.**
- **Authors.** Eoghan Stafford, Robert Trager and Allan Dafoe, political scientists and AI-governance researchers at GovAI and Oxford.
- **Funding.** None stated. The authors thank research assistants and audiences at FHI, GovAI, Dartmouth and APSA 2021.

## Facts
- **Model.**
  - A two-player race over discrete knowledge levels.
  - Each round, a player chooses whether to deploy, and at full or reduced capability.
  - Deploying at full capability risks disaster with probability δ0; deploying one level down carries a lower risk δ1.
  - Payoffs: disaster −1, losing −e ("enmity"), winning 0.
  - Equilibria are symmetric Markov-perfect.
- **Risk compensation, defined against moral hazard (fn 12, p. 4).** "Risk compensation is caused by decreasing the probability that a given action will cause harm …, whereas moral hazard is created by shifting the harm from a decision-maker to another party (Reynolds 2015)." ^f1
- **Illustrative parameters.** Figures use e = 0.3 and e = 0.6, δ1 = 0.05, σ1 = 0.5, σ2 = 0.05 and α = 0.25 (fn 42). ^f2

## Views
- **Safety improvements can raise total risk.** "there is also a risk compensation effect: the safety improvement increases incentives to implement recklessly. This leads to a counter-intuitive result: sometimes investments in safety can increase risk, by inducing actors to deploy more dangerous versions of a technology than they would have otherwise" (p. 4). ^v1
- **They help only once the technology is already safe enough.** "safety insights decrease overall risk only when the technology is already sufficiently safe, and the level at which a technology is already sufficiently safe decreases in enmity" (p. 4). ^v2
- **Lower enmity is always weakly good.** "minimum overall disaster risk is weakly increasing in enmity" (p. 20). ^v3
- **Advice to safety researchers.** Researchers "should consider the possibility that sharing incremental safety insights could backfire in some situations because of risk compensation", and it may sometimes be "preferable to wait to share the results of safety research until it has progressed far enough" (p. 29). The authors say the effect requires restrictive conditions. ^v4

## Summary
This is the main formal treatment of risk compensation in AI-style technology races. A safety improvement (lower δ0) has two effects:
- **Direct effect.** Disaster is less likely in any given equilibrium.
- **Strategic effect.** The improvement can shift play to an equilibrium where both sides deploy at full capability.

So overall risk is non-monotonic in safety. It is lowest when the risky technology is very safe, or so dangerous that players hold back. A second result: a close race can be safer than one with a frustrated, capable laggard.

The paper does not discuss resilience or recovery capacity. The following extension is my own inference (claude-opus-5-5), not the authors'. Recovery capacity lowers the *cost* of disaster rather than its *probability*. In this model, payoffs are expressed relative to the disaster cost. Shrinking that cost while the cost of losing stays fixed is therefore equivalent to raising effective enmity. Since minimum disaster risk weakly increases with enmity (^v3), the model suggests that resilience available to the racers could weakly *raise* the probability of disaster.

This is the sharpest formal statement of the risk-compensation worry about restart or recovery capacity held by actors who could take catastrophic risks. It needs the paper's own caveats: restrictive functional forms, and analysis of the minimum-risk equilibrium only.

## Key numbers
- Fig. 1 discussion (p. 19). With δ0 below "about 17%", the only equilibrium is full deployment. Between about 17% and 20%, the laggard holds back. Above about 20%, an even safer equilibrium exists.
- Payoffs: disaster −1, losing −e, winning 0 (model section).

## Methods and limits
- A stylised game with fixed research speed and discrete knowledge levels.
- Results are partly numerical, and the appendices with proofs were not read.
- It is a draft that its authors ask not to be cited or distributed.

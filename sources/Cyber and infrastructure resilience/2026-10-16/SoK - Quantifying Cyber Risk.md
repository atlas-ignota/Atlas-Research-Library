---
type: "source"
kind: "paper"
title: "SoK: Quantifying Cyber Risk"
author: ["Woods, Daniel W.","Böhme, Rainer"]
issued: "2021-05"
publisher: "2021 IEEE Symposium on Security and Privacy (SP)"
link: "https://doi.org/10.1109/SP40001.2021.00053"
doi: "10.1109/SP40001.2021.00053"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SoK: Quantifying Cyber Risk

**Provenance.** DOI metadata verified using the bibliography helper. Read the author/prepublication PDF hosted by the [Oakland SoK archive](https://oaklandsok.github.io/papers/woods2021pre.pdf), especially the causal model, mitigation-study synthesis and limitations; not the IEEE typeset edition. The manuscript is explicitly dated 24 November 2020 and uses the expanded title Systematization of Knowledge: Quantifying Cyber Risk. No separate arXiv identifier was used. SoK - Quantifying Cyber Risk - Full text

**Who is behind it.** Academic security economics researchers Daniel Woods and Rainer Böhme, both at the University of Innsbruck in this manuscript. It acknowledges European Commission H2020-MSCA-IF2019 grant 894700. The manuscript presents a methodological systematization, not a vendor efficacy trial. It evaluates how prior studies infer security effects and where that inference breaks down.

## Facts

- The paper separates security, threat and exposure as latent explanatory factors and compromise from resulting harm (§II). It observes that harm studies often “sample exclusively from compromised entities”, preventing estimation of prevention frequency from that sample alone. Original synthesis, 2021. ^f1
- In its discussion of a webserver case-control study, previously compromised sites that updated had “22.6%” recompromise versus 33.5% among those never updating (§IV, discussion of [Vasek, Wadleigh and Moore, Hacking Is Not Random](https://tylermoore.utulsa.edu/tdsc15vasek.pdf) (reference 120)). These are repeated values, not a primary dataset read here; the original must be checked before reuse as an effect estimate. ^f2
- The systematization warns that some breach classifiers compare publicly breached large firms with random IP/domain samples and may detect population differences rather than breach risk (§IV, technical indicators). It finds “Actionable answers are unavailable” for intervention prioritization (§V). Original review finding, 2021, predating newer insurance studies. ^f3

## Views

- Woods and Böhme argue that security indicators become informative when threat and exposure are included; single security variables can produce reversed or spurious associations. Multivariable prediction still cannot generally isolate the causal effect of one control (§§IV–V). ^v1
- They favor comparable populations, multiple indicators, longer windows and ethically designed randomized notification/intervention studies. They explicitly separate systemic catastrophe modeling from ordinary firm-loss regressions (§V). ^v2

## Summary
The useful contribution is a causal framework for interpreting claims that security investments work or fail. Risk is not directly observed: compromise and harm are noisy realizations, and organizations face different attacker attention and amounts of exposed activity. More exposed firms may spend more on security while still having more incidents. An unadjusted positive association between spending and breaches can therefore be compatible with protective security.

The review also separates prevention from damage mitigation. A dataset containing only ransomware victims can test associations with payment behavior, but cannot estimate how adoption changes the chance of becoming a victim. Likewise a classifier with high accuracy can rely on proxies for organization size or prior compromise without telling a policymaker which intervention to buy. Different sampling frames for cases and controls are particularly dangerous.

The paper's negative judgment about actionable rankings applies to the literature available before 2021. It is not evidence that later insurer analyses are valueless; instead it supplies questions to ask of them: comparable populations, controls measured before events, threat/exposure adjustment, credible timing, and whether predictive importance is being confused with causal effects. It also warns that firm accounting losses omit harms to others, material for infrastructure externalities.

## Key numbers

- 22.6% versus 33.5% recompromise is a **secondary** illustration, not newly verified primary evidence (§IV).
- No original estimate of an individual control's claim-frequency or severity effect.

## Methods and limits
Systematization of empirical studies using a proposed causal/measurement model; no new insurer cohort. Framework is directed at ordinary organizational observational risk, not a complete account of adversarial systemic risk. Equations and figure relationships in the archived extraction should be checked in the linked PDF before technical reuse.

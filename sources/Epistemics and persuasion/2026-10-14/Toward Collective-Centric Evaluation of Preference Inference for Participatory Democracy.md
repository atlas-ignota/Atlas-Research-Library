---
type: source
kind: paper
title: "Toward Collective-Centric Evaluation of Preference Inference for Participatory Democracy"
author: ["Lequeu, Pierre-Antoine","Hafid, Salim","Lerner, Paul","Shafiabadi, Nazanin","Cave, Laurène","Mas, David","Cointet, Jean-Philippe","Piwowarski, Benjamin","Yvon, François"]
issued: "2026-09-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.02990"
arxiv: "2609.02990"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI representatives in collective decision-making"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward Collective-Centric Evaluation of Preference Inference for Participatory Democracy

**Provenance.** Dot draft candidate checked against targeted primary-source passages and surrounding methods/limitations during the importer run; no inference that the entire work was independently reread. Reading scope: Read dataset harmonization, split/metric protocol, principal metric-disagreement result and funding; supplementary results/code not audited.

**Who is behind it.** Authors include academic and civic-tech researchers; BPI-France AI For Democracy–Democratic Commons funding and GENCI-IDRIS computing support are disclosed. The source proposes its own collective representation metrics.

## Facts

- Observed votes are randomly partitioned with a "70-15-15 train-validation-test split" within each consultation. (§4, Experimental Protocol; as of 2026-09-10; original source). ^f1
- To harmonize platforms the analysis discards "neutral votes" and Remesh-only pairwise preferences, retaining agree/disagree votes. (§4, Datasets; as of 2026-09-10; original source). ^f2

## Views

- Lequeu and colleagues argue that highest balanced accuracy can coexist with worse aggregate approval-rate, community-stability or fairness scores; metric choice matters for participatory-democracy applications. ^v1

## Summary

The preference-inference paper asks whether individual predictive accuracy is enough for participatory decision systems. Collective outcomes can be distorted by which participants are misrepresented and how those errors interact with an aggregation rule. This motivates evaluating downstream decisions as well as average prediction scores. A proxy used in democratic participation also requires accountability and correction mechanisms beyond the statistical properties of its inference model.

Lequeu and colleagues argue that highest balanced accuracy can coexist with worse aggregate approval-rate, community-stability or fairness scores; metric choice matters for participatory-democracy applications.

Library assessment based on the imported draft and sampled checks: Approval-rate intervals use observed votes, not known complete preferences; selective participation can bias that reference. Random held-out observed votes need not represent missing votes. Community stability preserves a clustering heuristic, not necessarily meaningful political groups. Age/gender/political fairness comparisons cover only three datasets; Qwen3-8B is likewise restricted, not tested across all consultations. Reported 0.95 approval-interval coverage failure does not mean every inferred approval rate is implausible. Prefer dataset-level results over pooled rankings. Neither accurate imputation nor stable clusters supplies consent, political agency or actual policy influence.

Preference-imputation benchmark on observed consultation interactions; random held-out votes evaluate prediction while full inferred matrices evaluate collective metrics. This does not validate unseen consultations, missing-vote representativeness, democratic legitimacy or consent. These are worker interpretation limits.

Read dataset harmonization, split/metric protocol, principal metric-disagreement result and funding; supplementary results/code not audited.

## Key numbers

- 70/15/15 random vote split (§4).
- SBGCL, highest balanced accuracy, ranks fifth on ARHR/community stability and sixth on political community distortion (§4, Figure 2 discussion).

## Methods and limits

Preference-imputation benchmark on observed consultation interactions; random held-out votes evaluate prediction while full inferred matrices evaluate collective metrics. This does not validate unseen consultations, missing-vote representativeness, democratic legitimacy or consent. These are worker interpretation limits.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold in v2. Bib helper returns initial issued 2026-09-02; preserve v2 date 2026-09-10 separately rather than treating it as original publication date. Tier 2 recommended for current import rather than Tier 1 based only on targeted passage checking.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2609.02990v2)

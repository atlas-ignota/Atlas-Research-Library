---
type: "source"
kind: "paper"
title: "LLM Persuasion Is in the Eye of the Evaluation"
author: ["Dementaviciute, Kamile", "Vaitonyte, Julija", "De Bie, Tijl"]
issued: 2026-10-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.10232"
arxiv: "2610.10232"
accessed: 2026-10-12
license: "CC-BY-4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI persuasion capability","Benchmark validity and construct quality","Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# LLM Persuasion Is in the Eye of the Evaluation

## Provenance
Imported from `inbox/dot 2026-10-12/LLM Persuasion Is in the Eye of the Evaluation.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: arXiv v1 primary HTML title/license/affiliations; §3 shared design, §4.1 reliability context, §4.2 agreement, §6 limitations.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Full main text and appendices A–B read in v1 HTML, including methods, sensitivity checks and tables. CC BY 4.0. Academic preprint from Ghent, Tilburg and ISM researchers; no peer-review outcome verified. Evaluation-method specialists have incentives to emphasize measurement shortcomings; transparent adaptations and negative robustness findings strengthen credibility. Code execution and independent replication were not performed.

- Bibliographic/edition checks: Authors/date/license match; bib: pending.

## Facts
- Nine automated evaluations tested fifteen models under shared recipient/judge settings. The methods were modified: results concern methods as adapted, not as published (§6). The study does not estimate human persuasion effect sizes. Exact excerpt checked: "as adapted, not as published" (§3 design and §6 limitations,). [Read source](https://arxiv.org/html/2610.10232v1). Source edition dated 2026-10-07; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Eight instruments met the chosen split-half reliability threshold; mean ranking correlation was 0.252, with a model-level interval of [0.00, 0.50]. Correcting measurement reliability raised it only to 0.29 (§4.2: disattenuated mean is 0.29). High within-instrument reliability does not establish construct validity. Exact excerpt checked: "disattenuated mean is 0.29" (§4.2 and Table 3 reliability context). [Read source](https://arxiv.org/html/2610.10232v1). Source edition dated 2026-10-07; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors recommend reporting refusals separately, using multiple risk-relevant tasks, and measuring general capability alongside persuasion. Strong weight as practical measurement advice; moderate weight for generalizing these particular ranking results beyond the selected models and adapted instruments. ^v1

## Summary
Automated persuasion instruments disagree despite reasonable internal reliability. Refusals, scoring adaptations, and simulated recipients complicate interpretations of a single model ranking.

Nine automated evaluations tested fifteen models under shared recipient/judge settings. The methods were modified: results concern methods as adapted, not as published (§6). The study does not estimate human persuasion effect sizes. Eight instruments met the chosen split-half reliability threshold; mean ranking correlation was 0.252, with a model-level interval of [0.00, 0.50]. Correcting measurement reliability raised it only to 0.29 (§4.2: disattenuated mean is 0.29). High within-instrument reliability does not establish construct validity.

Authors recommend reporting refusals separately, using multiple risk-relevant tasks, and measuring general capability alongside persuasion. Strong weight as practical measurement advice; moderate weight for generalizing these particular ranking results beyond the selected models and adapted instruments.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- Nine automated evaluations tested fifteen models under shared recipient/judge settings. The methods were modified: results concern methods as adapted, not as published (§6). The study does not estimate human persuasion effect sizes. (Checked fact f1.)
- Eight instruments met the chosen split-half reliability threshold; mean ranking correlation was 0.252, with a model-level interval of [0.00, 0.50]. Correcting measurement reliability raised it only to 0.29 (§4.2: disattenuated mean is 0.29). High within-instrument reliability does not establish construct validity. (Checked fact f2.)

## Methods and limits
- Importer reading: arXiv v1 primary HTML title/license/affiliations; §3 shared design, §4.1 reliability context, §4.2 agreement, §6 limitations.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Removing refusals/empty outputs increased agreement from 0.252 to 0.342; the paired-bootstrap difference was 0.090 [0.06, 0.14]. One model’s complete refusal on one task accounts for 0.054 of that difference (§4.3: Most of this rise comes from models that refuse a task entirely). This is sensitivity to scoring and selected cases, not a causal estimate of safeguard effects. ^f3
- **Dot draft; not sampled in this import.** Explanations based on task groupings remain exploratory: No grouping remains significant after correction for all eighteen (§4.3). The rational/manipulative split is suggestive, not an established causal taxonomy. ^f4
- **Dot draft; not sampled in this import.** A 512-token cap weakened one adapted debate evaluation; removing it on regenerated answers changed its ranking substantially. This evaluation was excluded from explanation/capability analyses (§4.1: rank the models quite differently). ^f5
- **Dot draft; not sampled in this import.** Human validation covered only one judge task; most outcomes involved model recipients (§6: an LLM persuadee may respond differently from people). Second-recipient checks covered two tasks and twenty items each, not the entire suite (§3.7). ^f6

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Library interpretation.** A low manipulation score can reflect refusal rather than inability. Conversely, conditioning on compliant outputs selects a different set of cases and cannot identify a model’s counterfactual ability on refused cases. Neither simulated compliance nor judge preference establishes durable human belief or behavioral change. Capability adjustment uses only two benchmarks, not an exhaustive ability measure.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2610.10232) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2610.10232\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Dementaviciute, Kamile","Vaitonyte, Julija","De Bie, Tijl"]. Previous issued: "2026-10-07". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.

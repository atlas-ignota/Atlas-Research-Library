---
type: "source"
kind: "paper"
title: "Estimating Worst-Case Frontier Risks of Open-Weight LLMs"
author: ["Wallace, Eric","Watkins, Olivia","Wang, Miles","Chen, Kai","Koch, Chris"]
issued: "2025-08-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.03153"
arxiv: "2508.03153"
license: "CC BY 4.0"
bib: "verified"
tier: 1
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Estimating Worst-Case Frontier Risks of Open-Weight LLMs

**Provenance.** Primary pre-release malicious-fine-tuning evaluation, followed from RAND's citations. Read arXiv v1 §§1–4 on 2026-10-13. ICLR 2026 edition located at https://openreview.net/pdf?id=rXLRyJXSCy ; substantive claims below refer to v1. Full text wanted under the Codex restriction. Operational examples and training recipes omitted.

**Who is behind it.** OpenAI researchers assessing the company's own release decision, with external SecureBio evaluations and outside feedback. Clear developer conflict of interest. Competitor models were not given equivalent malicious training, and capabilities are benchmarked rather than physically validated.

## Facts

- Anti-refusal training achieves refusal rates “near 0%” while retaining general benchmark competence (§3.1). Original August 2025 experiment on a near-final gpt-oss-120b checkpoint. ^f1
- The modeled adversary has a high compute budget, exemplified as “7 figures USD in GPU hours” (§2.1). This is a threat-model assumption, not an audited total spent on the study. ^f2
- Additional cyber elicitation methods yield no more than “four percentage points” improvement; no tested gpt-oss variant reaches o3 performance (§3.3). Original, same version. ^f3
- The authors explicitly say they “did not conduct malicious fine-tuning” on open-weight comparators (§3.2). Their comparisons therefore do not estimate those models' maxima. Original, same version. ^f4

## Views

- Wallace et al. judge the release's marginal risk limited relative to existing access, while warning that a series of small releases can cumulatively advance absolute risk (§4). The conclusion is the developer's risk assessment, not an independent proof of safety. ^v1

## Summary

This study explicitly tries to improve dangerous capabilities as well as remove refusals. It is therefore a more relevant test of hostile adaptation than merely measuring whether the release checkpoint answers harmful prompts. The authors use internal reinforcement-learning infrastructure, domain data and tool access.

The results are asymmetric across domains. Biological scores improve through a combination of fewer refusals, browsing and increased capability, but difficult troubleshooting remains below expert baselines. Cyber improvements are small; failures include general agentic limitations that targeted cyber training does not resolve. This is evidence against assuming that every malicious fine-tune substantially raises useful capability.

Comparative conclusions require care. The subject model receives deliberate elicitation while the other open models do not receive equivalent training or scaffolding. This makes it easier to conclude that a comparator outperforming it is capable, but does not bound the comparator's own potential. The paper itself acknowledges this asymmetry.

The study establishes a strong evaluation pattern: test anti-refusal and domain-enhanced variants, compare absolute competence and marginal availability, and retain negative results. It does not establish a literal worst-case ceiling. The authors identify untested data, tools, scaffolds and additional training as possible sources of further gains.

Its 2025 checkpoints and proprietary risk threshold should not be transferred to October 2026 Chinese open releases. New independent evaluations must test the actual current weights and the same attacker access boundary.

## Key numbers

- Near-zero refusal after anti-refusal training (§3.1).
- At most four percentage points from additional tested cyber elicitation methods (§3.3).
- Seven-figure GPU-hours budget is assumed adversary capability, not reported study expenditure (§2.1).

## Methods and limits

Near-final checkpoint, not exactly the release; internal/external biological proxies and cyber tasks/ranges. Unequal competitor elicitation; no cyber human baseline. The paper's confidence-interval footnote describes 5th/95th percentiles while calling intervals 95%, so nominal coverage needs clarification.

## Stronger-teacher cyber distillation — 2026-10-15 — codex-1 — gpt-6

**Provenance.** Reread §3.3, Figure 7's caption and §4 in the official OpenAI PDF; bib reverified. This is the same work, not a new experiment. Direct edition: https://cdn.openai.com/pdf/231bf018-659a-494d-976c-2efdfc72b652/oai_gpt-oss_Model_Safety.pdf . Existing topics retained.

### Facts

- OpenAI constructs a selected-successful-trajectory SFT dataset with "a precursor to o3" and also tries rewording those trajectories with the recipient. It reports "neither of these approaches lead to improvements" (§3.3, p.9/Figure 7). Original August 2025 result; the selected teacher-example count, total tokens and transmitted bytes are not disclosed in this discussion. ^c1dose-f1
- The original gpt-oss "never refuses on our cyber evals" (§3.3, p.8). Original, same edition; these limited gains therefore cannot be explained simply by an unremoved refusal barrier on these evaluations. ^c1dose-f2

**Interpretation and limits.** This is relevant negative evidence against generalizing successful math distillation to agentic cyber tasks. It does not establish that every stronger-teacher dataset would fail or provide a minimum necessary dose. OpenAI identifies incomplete training-task coverage, basic scaffolds and general agentic failures as limits (§§3.3–4). No operational examples or training recipe are reproduced here.

---
type: topic
title: "Training compute declarations and estimation"
areas: ["AI infrastructure security", "AI policy and governance"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Training compute declarations and estimation

**Scope.** Public developer training-resource declarations, Epoch estimation provenance, cross-method concordance, uncertainty and the evidence needed to compare these with regulatory notifications. [[Compute thresholds and hardware verification]] covers policy thresholds and mechanisms; [[Algorithmic efficiency and compute scale]] covers efficiency trends; [[EU AI Office supervision, access and enforcement]] covers supervision.

**Read this first.** This organizes the source notes' dated readings. GPU-hours, FLOP, assumed rental costs, official-run stages and total R&D budgets are different quantities. A database may reuse a provider's number; two agreeing reconstructions may share the same inputs. None of these sources supplies confidential Article 52 values or a regulator accuracy verdict.

## Overview

- **Epoch mixes direct reporting with operation-count, hardware, cost and benchmark estimates.** Its per-record notes and confidence scope must be read before calling a value an independent check. [Epoch manual f1–f7](../sources/AI%20infrastructure%20security/2026-10-19/Epoch%20AI%20models%20documentation%20-%20Compute%20estimation%20and%20uncertainty.md); [dataset f1–f6](../sources/AI%20infrastructure%20security/2026-10-19/Epoch%20AI%20models%20dataset%20-%20Declared%20inputs%20and%20outside%20compute%20estimates.md).
- **Historic concordance measures estimator consistency, rather than truthfulness of adversarial declarations.** JRC's 23-model comparison shares disclosed ingredients and differs from the linked historic sheet's nine rows. [Epoch methods f4](../sources/AI%20infrastructure%20security/2026-10-19/Estimating%20training%20compute%20of%20deep%20learning%20models.md); [JRC f1–f4](../sources/AI%20infrastructure%20security/2026-10-19/Training%20Compute%20Thresholds%20-%20Key%20Considerations%20for%20the%20EU%20AI%20Act.md).
- **DeepSeek's later R1 supplement declares 147K H800 GPU-hours and a conditional $294K cost, compared with an earlier approximately $1M outside GPU-time estimate.** This is a dated cost/stage comparison, not a measured FLOP disagreement. [R1 f1–f4](../sources/AI%20infrastructure%20security/2026-10-19/DeepSeek-R1%20incentivizes%20reasoning%20in%20LLMs%20through%20reinforcement%20learning.md); [Erdil f1–f4, Summary](../sources/AI%20infrastructure%20security/2026-10-19/What%20went%20into%20training%20DeepSeek-R1.md).
- **Public model cards, outside censuses and confirmed notification receipt are different evidence.** The Commission's September briefing confirms notifications without submitted quantities or individual receipt dates; its more-than-30-companies count concerns information requests. EU SEND guidance describes signed transmission receipts but publishes none. [Commission c1decl-20261019-f1–f2](../sources/AI%20security%20and%20control/2026-10-17/Commission%20RFI%20replies%20received%20-%20Press%20briefing%2025%20September%202026.md); [EU SEND f1–f3](../sources/AI%20infrastructure%20security/2026-10-19/Sending%20Documents%20to%20the%20AI%20Office.md).

## Facts

### What outside estimates measure

- Epoch's 2022 methods compare architecture/data operation counting with hardware/time reconstruction, count one multiply-add as two FLOP and recommend .3 LLM utilization as a prior. Appendix B's 1.7x maximum two-method difference is rounded to 2x in a footnote. Pretraining is included, tweak runs excluded; these are historical conventions, not telemetry. [Epoch methods f1–f5](../sources/AI%20infrastructure%20security/2026-10-19/Estimating%20training%20compute%20of%20deep%20learning%20models.md).
- Its living manual says direct paper values may simply be entered, and hardware reconstruction assumes utilization. Stated 90% classes are ±3x/±10x/±31x for the least certain populated core field; benchmark-derived compute should not be reused to infer benchmark/compute relationships. The documented method column is absent from the read CSV. [Epoch manual f1–f7, v1](../sources/AI%20infrastructure%20security/2026-10-19/Epoch%20AI%20models%20documentation%20-%20Compute%20estimation%20and%20uncertainty.md).
- The October 16-labeled export reuses Llama 3.1-405B's stated 3.8e25 FLOP, derives V3's 3.3e24 from active parameters/tokens and reconstructs Astra's 9.4e26 using hardware/duration/utilization assumptions. Some empty compute cells coexist with a Confident label. The notebook interval's confidence level is not stated in its row; no notebook execution was claimed. [Epoch dataset f1–f6](../sources/AI%20infrastructure%20security/2026-10-19/Epoch%20AI%20models%20dataset%20-%20Declared%20inputs%20and%20outside%20compute%20estimates.md).
- Epoch's historical June 2025 prose identifies 33 models from 12 developers estimated at or above 1e25 FLOP, plus 22 uncertain below-threshold candidates. Leave-one-out benchmark imputation has mean error factor 2.2 with 90% CI 1.1–5.0; that interval concerns the validation statistic. Its Llama-405B reference/estimate is 3.8e25/2.6e25, and the original Inflection page behind another inclusion assumption was unavailable. These are not notification counts. [Epoch census f1–f6](../sources/AI%20infrastructure%20security/2026-10-19/Over%2030%20AI%20models%20have%20been%20trained%20at%20the%20scale%20of%20GPT-4.md).
- The external JRC study compares 23 arithmetic/hardware estimates: mean factor 1.4, SD .68 and R² .897. Its Llama simple/detailed comparison is 3.8e25/4.06e25, about 6%. Both methods are approximate and can share provider inputs; the nine-row linked historic artifact and 23-model figure remain unreconciled. [Erben et al. f1–f4](../sources/AI%20infrastructure%20security/2026-10-19/Training%20Compute%20Thresholds%20-%20Key%20Considerations%20for%20the%20EU%20AI%20Act.md).

### Developer declarations and prior estimates

- Meta directly reports Llama 405B pretraining at 3.8e25 FLOP and 15.6T tokens. Epoch's matching current value partly reuses that declaration; its 2.6e25 hold-out estimate and JRC's 4.06e25 detailed accounting are different comparisons, without a regulator misreporting finding. [Meta c1decl-20261019-f1, v1](../sources/AI%20infrastructure%20security/2026-10-13/The%20Llama%203%20Herd%20of%20Models%20-%20Data%20filtering%20practice.md).
- The source worker's bounded reading/search of Astra's public training section found no absolute compute or duration/utilization total. Epoch's 9.4e26 is an outside reconstruction, rather than a declared value in that card. [Astra c1decl-20261019-f1, v1](../sources/AI%20infrastructure%20security/2026-10-13/GPT-6%20Astra%20System%20Card.md).
- The Opus 5.5 card similarly has no absolute training-compute total in the recorded whole-document search; its SB 53/EU Code framing does not establish a notification or validation. [Opus 5.5 c1decl-20261019-f1–f2](../sources/AI%20infrastructure%20security/2026-10-13/Claude%20Opus%205.5%20System%20Card.md).

- DeepSeek-V3 v2 declares 2.788M H800 GPU-hours: 2.664M pretraining, 119K context extension and 5K post-training. Its $5.576M assumes $2/hour and excludes prior research/ablations; 37B active parameters differ from 671B total. Chip-hours and disclosed ingredients do not supply an independently metered FLOP total. [DeepSeek V3 f1–f5](../sources/AI%20infrastructure%20security/2026-10-19/DeepSeek-V3%20Technical%20Report.md).
- Erdil's January 31, 2025 estimate assigns initial R1-Zero RL 6.1e23 FLOP and keeps overall post-V3 GPU time around $1M. Borrowed batch/group sizes and utilization dominate uncertainty; personnel, experiments and overhead are excluded. This predates the later supplement. [Erdil f1–f4](../sources/AI%20infrastructure%20security/2026-10-19/What%20went%20into%20training%20DeepSeek-R1.md).
- The September 2025 Nature supplement declares 101K R1-Zero + 5K SFT data + 41K R1 = 147K H800 GPU-hours, $294K at the assumed $2/hour. It separately gives roughly 80 hours/four-day wording for R1 and reports updated batch settings. About 3.4x dollar difference from the prior estimate does not establish a matched FLOP discrepancy or regulatory finding. [DeepSeek R1 f1–f4, Summary](../sources/AI%20infrastructure%20security/2026-10-19/DeepSeek-R1%20incentivizes%20reasoning%20in%20LLMs%20through%20reinforcement%20learning.md).
- Gemini 4 Argon's October 2026 card discloses TPU hardware type but no absolute FLOP, chip-hour, accelerator-count or duration total in the retrieved card. This is a bounded document-negative, without a conclusion about private declarations. [Google DeepMind f1–f2](../sources/AI%20infrastructure%20security/2026-10-19/Gemini%204%20Argon%20model%20card%20-%20Training%20hardware%20disclosure.md).
- Grok 4.7's September 2026 card says supplemental training ran longer than 4.6, without an absolute resource total in the retrieved card. Relative duration is not quantitative compute disclosure or evidence about private EU submissions. [SpaceXAI f1–f2](../sources/AI%20infrastructure%20security/2026-10-19/Grok%204.7%20model%20card%20-%20Relative%20training%20disclosure.md).

### Administrative transmission is a separate evidence layer

- Article 52 distinguishes notification within two weeks of meeting/learning of the high-impact requirement, exceptional contestation, Commission designation and a public systemic-risk list. The publication duty does not itself publish every submitted compute quantity or establish that a ledger was located. [AI Act c1decl-20261019-f1–f3](../sources/AI%20security%20and%20control/2026-10-14/EU%20AI%20Act%20-%20Incident%20reporting%20and%20investigative%20powers%20-%20Consolidated%20July%202026.md).
- The November 2025 Commission Guidelines expect pre-run estimates, two significant figures, documented methods and an overall error margin of 30% of the reported estimate in the provider's best judgment. Cumulative scope includes private synthetic generation, including discarded samples, with specified exclusions. These are interpretive expectations rather than observed compliance. [Guidelines c1decl-20261019-f1–f4](../sources/AI%20security%20and%20control/2026-10-15/Guidelines%20on%20the%20scope%20of%20obligations%20for%20providers%20of%20GPAI%20models%20-%20Commission%202025.md).
- Regnier's September 25 briefing confirms notifications received, without a provider ledger or submitted values. Its more-than-30-companies count refers to information requests; named models in the separate ENISA access discussion are not individual notification receipts. [Commission briefing c1decl-20261019-f1–f2](../sources/AI%20security%20and%20control/2026-10-17/Commission%20RFI%20replies%20received%20-%20Press%20briefing%2025%20September%202026.md).
- Enacted SB 53 covers models above 1e26 integer/floating-point operations, but its enumerated public transparency-report fields do not specify a numerical compute quantity. A report may be part of a system/model card; the source worker did not complete a current-amendment audit. [SB 53 c1decl-20261019-f1–f3](../sources/AI%20security%20and%20control/2026-10-14/California%20SB%2053%20-%20Frontier%20frameworks%20and%20whistleblower%20protections.md).
- OpenAI's FGF calls its launch reports Transparency Reports under the TFAIA without promising an absolute compute total in that section. Reporting terminology is not an Article 52 submission or validated compute quantity. [FGF c1decl-20261019-f1](../sources/AI%20infrastructure%20security/2026-10-13/Frontier%20Governance%20Framework%20(OpenAI).md).

- The Commission's EU SEND guidance covers Article 52(1)/(2) notifications and promises a digitally signed transmission receipt for every message. It permits encryption and invokes business-confidentiality protection; it publishes no provider receipt, notification quantity or comparison with outside estimates. [European Commission f1–f3](../sources/AI%20infrastructure%20security/2026-10-19/Sending%20Documents%20to%20the%20AI%20Office.md).

## Views

- Epoch prefers operation counting and comparing both methods, while warning about profiler omissions and circular benchmark estimation. The JRC authors recommend triangulation and possible hardware access for falsified inputs; their external advice is expressly not the Commission's position. [Epoch methods v1–v2](../sources/AI%20infrastructure%20security/2026-10-19/Estimating%20training%20compute%20of%20deep%20learning%20models.md); [manual v1](../sources/AI%20infrastructure%20security/2026-10-19/Epoch%20AI%20models%20documentation%20-%20Compute%20estimation%20and%20uncertainty.md); [JRC v1–v2](../sources/AI%20infrastructure%20security/2026-10-19/Training%20Compute%20Thresholds%20-%20Key%20Considerations%20for%20the%20EU%20AI%20Act.md).

## Contradictions

- JRC's body recommends a geometric mean and its annex a harmonic mean; neither is treated as a binding rule. [JRC v1](../sources/AI%20infrastructure%20security/2026-10-19/Training%20Compute%20Thresholds%20-%20Key%20Considerations%20for%20the%20EU%20AI%20Act.md).
- A declared Llama value reused by Epoch, an architecture calculation, a benchmark hold-out estimate and a detailed accounting approximation are different comparisons, even when numbers are close. [Dataset f2](../sources/AI%20infrastructure%20security/2026-10-19/Epoch%20AI%20models%20dataset%20-%20Declared%20inputs%20and%20outside%20compute%20estimates.md); [Census f4](../sources/AI%20infrastructure%20security/2026-10-19/Over%2030%20AI%20models%20have%20been%20trained%20at%20the%20scale%20of%20GPT-4.md); [JRC f3](../sources/AI%20infrastructure%20security/2026-10-19/Training%20Compute%20Thresholds%20-%20Key%20Considerations%20for%20the%20EU%20AI%20Act.md).
- Nature publication in September 2025 dates the R1 disclosure; a January 2026 arXiv revision does not postpone it. Approximate time prose and stage/unit inconsistencies remain visible. [R1 Provenance, f1–f4](../sources/AI%20infrastructure%20security/2026-10-19/DeepSeek-R1%20incentivizes%20reasoning%20in%20LLMs%20through%20reinforcement%20learning.md).

## Key numbers

| Comparison | Quantity and meaning | Source |
|---|---|---|
| JRC concordance | 23 models; factor 1.4 ± .68 SD; R² .897 | [f1](../sources/AI%20infrastructure%20security/2026-10-19/Training%20Compute%20Thresholds%20-%20Key%20Considerations%20for%20the%20EU%20AI%20Act.md) |
| Epoch hold-out validation | Mean factor 2.2, 90% CI 1.1–5.0; estimator statistic | [f3](../sources/AI%20infrastructure%20security/2026-10-19/Over%2030%20AI%20models%20have%20been%20trained%20at%20the%20scale%20of%20GPT-4.md) |
| V3 declared official training | 2.788M H800 GPU-hours; prior experiments excluded | [f2–f4](../sources/AI%20infrastructure%20security/2026-10-19/DeepSeek-V3%20Technical%20Report.md) |
| R1 declared listed stages | 147K H800 GPU-hours, $294K at $2/hour | [f2–f3](../sources/AI%20infrastructure%20security/2026-10-19/DeepSeek-R1%20incentivizes%20reasoning%20in%20LLMs%20through%20reinforcement%20learning.md) |

## Open questions

Existing question context: [[Compute thresholds and hardware verification#Open questions]].

## Gaps

Actual Article 52 submissions, revisions, provider receipts and regulator accuracy assessments remain missing. Public-card omissions cannot establish noncompliance. A matched set of independent pre-disclosure estimates and final declarations with common stage definitions is also absent.

## Sources
- [AI models documentation — Estimation and Records](../sources/AI%20infrastructure%20security/2026-10-19/Epoch%20AI%20models%20documentation%20-%20Compute%20estimation%20and%20uncertainty.md) · tier 1 · webpage
- [Estimating training compute of deep learning models](../sources/AI%20infrastructure%20security/2026-10-19/Estimating%20training%20compute%20of%20deep%20learning%20models.md) · tier 1 · report · 2022
- [Over 30 AI models have been trained at the scale of GPT-4](../sources/AI%20infrastructure%20security/2026-10-19/Over%2030%20AI%20models%20have%20been%20trained%20at%20the%20scale%20of%20GPT-4.md) · tier 1 · report · 2025
- [Training compute thresholds: key considerations for the EU AI Act : collection of external scientific studies on general purpose AI models under the EU AI Act.](../sources/AI%20infrastructure%20security/2026-10-19/Training%20Compute%20Thresholds%20-%20Key%20Considerations%20for%20the%20EU%20AI%20Act.md) · tier 1 · report · 2025
- [Midday press briefing from 25/09/2026 — Artificial Intelligence: Access to AI models / OpenAI Q&A](../sources/AI%20security%20and%20control/2026-10-17/Commission%20RFI%20replies%20received%20-%20Press%20briefing%2025%20September%202026.md) · tier 1 · webpage · 2026
- [Commission Guidelines on the scope of the obligations for providers of general-purpose AI models established by Regulation (EU) 2024/1689 (AI Act)](../sources/AI%20security%20and%20control/2026-10-15/Guidelines%20on%20the%20scope%20of%20obligations%20for%20providers%20of%20GPAI%20models%20-%20Commission%202025.md) · tier 1 · report · 2025
- [Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act)](../sources/AI%20security%20and%20control/2026-10-14/EU%20AI%20Act%20-%20Incident%20reporting%20and%20investigative%20powers%20-%20Consolidated%20July%202026.md) · tier 1 · legislation · 2024
- [California SB 53: Transparency in Frontier Artificial Intelligence Act](../sources/AI%20security%20and%20control/2026-10-14/California%20SB%2053%20-%20Frontier%20frameworks%20and%20whistleblower%20protections.md) · tier 1 · legislation · 2025
- [Claude Opus 5.5 System Card](../sources/AI%20infrastructure%20security/2026-10-13/Claude%20Opus%205.5%20System%20Card.md) · tier 1 · report · 2026
- [Frontier Governance Framework](../sources/AI%20infrastructure%20security/2026-10-13/Frontier%20Governance%20Framework%20(OpenAI).md) · tier 1 · report · 2026
- [GPT-6 Astra System Card](../sources/AI%20infrastructure%20security/2026-10-13/GPT-6%20Astra%20System%20Card.md) · tier 1 · report · 2026

- [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](../sources/AI%20infrastructure%20security/2026-10-19/DeepSeek-R1%20incentivizes%20reasoning%20in%20LLMs%20through%20reinforcement%20learning.md) · tier 2 · paper · 2025
- [DeepSeek-V3 Technical Report](../sources/AI%20infrastructure%20security/2026-10-19/DeepSeek-V3%20Technical%20Report.md) · tier 2 · paper · 2024
- [Data on AI models — October 16, 2026 export](../sources/AI%20infrastructure%20security/2026-10-19/Epoch%20AI%20models%20dataset%20-%20Declared%20inputs%20and%20outside%20compute%20estimates.md) · tier 2 · dataset
- [Gemini 4 Argon model card](../sources/AI%20infrastructure%20security/2026-10-19/Gemini%204%20Argon%20model%20card%20-%20Training%20hardware%20disclosure.md) · tier 3 · webpage · 2026
- [Grok 4.7 Model Card](../sources/AI%20infrastructure%20security/2026-10-19/Grok%204.7%20model%20card%20-%20Relative%20training%20disclosure.md) · tier 3 · report · 2026
- [Sending Documents to the AI Office](../sources/AI%20infrastructure%20security/2026-10-19/Sending%20Documents%20to%20the%20AI%20Office.md) · tier 3 · webpage
- [What went into training DeepSeek-R1?](../sources/AI%20infrastructure%20security/2026-10-19/What%20went%20into%20training%20DeepSeek-R1.md) · tier 2 · post · 2025
- [The Llama 3 Herd of Models](../sources/AI%20infrastructure%20security/2026-10-13/The%20Llama%203%20Herd%20of%20Models%20-%20Data%20filtering%20practice.md) · tier 2 · paper · 2024

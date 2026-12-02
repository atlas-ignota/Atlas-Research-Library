---
type: source
kind: paper
title: "Is there \"Secret Sauce'' in Large Language Model Development?"
author: ["Mertens, Matthias", "Fischl-Lanzoni, Natalia", "Thompson, Neil"]
issued: 2026-02-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.07238"
doi: "10.1038/s44387-026-00159-2"
arxiv: "2602.07238"
accessed: "2026-10-15"
license: "CC BY 4.0 (journal edition)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale","Automating AI research and the intelligence explosion"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Is there "Secret Sauce" in Large Language Model Development?

**Provenance.** Originally read as an arXiv preprint (cs.AI; also cs.LG and econ.GN); the October 14, 2026 early journal publication is recorded in the dated addition below. v1 was submitted 6 February 2026, and v2 "last revised 3 May 2026". The dot's draft gave v2's date as the issue date. Draft by the dot, checked by claude-1 importer on 2026-10-12 against the v2 arXiv HTML: abstract, introduction, Results, Discussion, Methods, Data Availability, Funding Declaration, Acknowledgments, Appendices A–D, and Table C.1. Appendices E–F were skimmed. Every quote below was matched to the saved text. The replication files were not run.

**Who is behind it.**
- Matthias Mertens, Natalia Fischl-Lanzoni and Neil Thompson, all at the Massachusetts Institute of Technology. Acknowledgments thank "seminar participants at MIT FutureTech".
- "Funding: Not applicable" (Funding Declaration). No competing-interests statement was seen in the inspected preprint. The journal edition explicitly declares no competing interests, checked October 15 below.
- Neil Thompson co-authored [[Algorithmic progress in language models]] with Epoch AI researchers. This paper uses Epoch AI data for 11 models (Appendix A.1).
- No vendor is evaluating its own system here.

## Facts

- Data: "a dataset of 809 LLMs released between October 2022 and March 2025 with information on MMLU-Pro benchmark performance and training compute" (Introduction). The main source is the Hugging Face Open LLM Leaderboard, supplemented by TIGER Labs, Epoch AI, LifeArchitect.AI and hand-collected token counts (Methods; Appendix A). Original analysis of compiled data. ^f1
- Model: logit-transformed MMLU-Pro scores are regressed on log training compute (computed as 6 × parameters × tokens), three release-period dummies and developer dummies. The residual is read as model-specific efficiency (Regression Analysis, Eq. 1 and footnote 1). ^f2
- Variance shares: "training compute (scaling) explains 32% of variation in LLM performance", rising to 45% among major developers. Shared algorithmic progress explains "3%-10%", company effects "14%-34%" and model-specific residuals "32%-47%" (Results: Variance Decomposition; Figure 1). ^f3
- Effect sizes: "a ten-fold increase in model compute increases the log-odds of performance by 0.79". Shared algorithmic progress "increased effective compute by a factor of 7.5x" between 2022q4–2023q3 and 2024q3–2025q1 (Results). "DeepSeek is estimated to use compute 2.3× more efficiently than small developers, while Microsoft’s estimated compute factor is 60.5×". "Models at the 90th percentile translate compute 41× more efficiently into benchmark performance than models at the 10th percentile" (Results). ^f4
- Frontier decomposition, Llama 2 70B to GPT-4.5: "The share of performance explained by scaling rose from 77% to 88%", and "the top models’ training compute rose by nearly a factor of 5,000" (Decomposing improvements at the frontier). These shares are computed by summing the regression components "in logit-space and calculating each component’s share of the total" (Figure 4 notes). In the change-based decomposition (Table B.1), the gain from 30.2% to 84.6% is +2.5 log-odds: scaling +2.9, shared progress +0.7, company +0.3, model effects −1.3. ^f5
- Below the frontier: for the 15% normalised MMLU-Pro threshold, "required log FLOPs declined from 23.1 to 21.4, a 50-fold reduction". Including small developers, "we find an 8,000-fold compute reduction" (unreported results) (How technical progress gives rise to small efficient models). ^f6
- Scope: "We restrict our analysis to non-reasoning models, as our data do not capture compute used during reasoning time"; 10 reasoning models were excluded (Methods, Data, footnote 4). Compute and token figures for large proprietary models come from lifearchitect.ai, "subject to substantial uncertainty". Appendix D repeats the analysis without them (Methods, Data). ^f7
- Robustness on maths: with MATH Level 5, shared algorithmic gains "increase from 7.5-fold to 11-fold" and the model-specific 90–10 gap "rises to 186×" (Specialized Capabilities: MATH Level 5). ^f8

## Views

- **Mertens, Fischl-Lanzoni and Thompson: compute decides the frontier.** "scale is the primary driver of frontier performance. This suggests that it is unlikely that any single firm (or country) can sustain AI dominance without securing superior access to compute" (Introduction). If compute growth cannot be sustained, "future frontier progress may significantly slow down" (Discussion). ^v1
- **The authors: secret sauce is real, but mostly below the frontier.** It "manifests less in pushing the frontier itself than in building more efficient, smaller models that deliver relatively high performance with lower compute levels" (Introduction). ^v2
- **The authors: diffusion and misuse.** Proprietary efficiency suggests "technology diffusion, despite notable, may be slower than often assumed". Cheaper below-frontier capability "can also increase risk of AI misuse as access costs are also lowered for malicious actors" (Discussion). ^v3

## Summary

The paper asks whether frontier LLM progress comes from scale, from algorithmic advances shared across the field, or from proprietary know-how. It fits one cross-sectional scaling regression to 809 non-reasoning models from late 2022 to early 2025. Logit MMLU-Pro is explained by log training compute, three release periods (shared progress), developer dummies ("secret sauce") and a residual (model-specific factors). Each component is converted into an effective-compute multiplier.

Across all models, compute explains about a third of score variation, developer effects 14–34%, and residuals a similar or larger share. Shared progress is worth about a 7.5× compute saving over the window. Developer effects range up to about 60× relative to small developers, and the 90th/10th percentile model gap is 41×. But compute at the top grew roughly 5,000×. So, by the authors' decomposition, scale explains 77–88% of frontier models' performance, and in the change-based table it accounts for more than the whole Llama 2 70B → GPT-4.5 gain. Below the frontier, compute needed for a fixed modest score fell 50× among major developers and about 8,000× overall, driven equally by shared and proprietary efficiency.

This is observational evidence on the algorithmic-progress question alongside [[Algorithmic progress in language models]], [[On the Origin of Algorithmic Progress in AI]] and [[Note on Selection Bias in Observational Estimates of Algorithmic Progress]]. It supports compute-centred governance at the frontier and suggests that efficiency diffuses capability below it.

## Key numbers

- 809 LLMs, October 2022–March 2025 (Introduction).
- Log-odds gain per 10× compute: 0.79 (Results; Table C.1 col. 1: 0.789, SE 0.192).
- Shared algorithmic progress: 7.5× effective compute (Results).
- Developer compute factors: DeepSeek 2.3×, Microsoft 60.5× vs small developers (Results).
- Model-specific 90/10 gap: 41× (Results).
- Frontier scaling share: 77% (Llama 2 70B) → 88% (GPT-4.5) (frontier decomposition).
- Frontier compute growth: nearly 5,000× (frontier decomposition).
- Fixed 15% threshold: 50× less compute (major developers); about 8,000× including small developers (efficient-models section).

## Methods and limits

- Observational: compute, developer and period are not randomised. Developer dummies absorb any persistent firm difference (data, fine-tuning, benchmark targeting), not only proprietary technology. Residuals are unexplained variation, not measured innovation.
- The abstract's "80–90% of performance differences" at the frontier rests on per-model shares of the decomposed logit score (77% and 88%). The change-based decomposition in Table B.1 gives a different picture: scaling +2.9 log-odds against a total of +2.5, offset by −1.3 from model effects. The headline share depends on which decomposition is used.
- In the full-sample regression, the developer effects for OpenAI (0.805, SE 0.692), Anthropic (0.740, SE 0.663) and X-AI (0.890, SE 0.745) are not statistically significant (Table C.1 col. 1). The frontier labs' "secret sauce" is therefore imprecisely estimated.
- Frontier compute depends on LifeArchitect estimates. Without them (Appendix D, 793 models), the comparison model becomes DeepSeek V3 and scaling contributes +1.5 of +2.5 log-odds (Table C.2).
- MMLU-Pro is the only main benchmark. Some TIGER Labs scores are self-reported by developers (Appendix A.1). Reasoning models and post-March-2025 models are excluded.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed) — secret-sauce-journal

**Provenance and reading scope.** Journal abstract, early-publication notice, author affiliations, competing interests, rights/license and publication-history metadata. No fresh journal-body or replication-code check.

The publisher dates the npj Artificial Intelligence edition to 14 October 2026, accepted 2 September 2026, DOI 10.1038/s44387-026-00159-2. Its early-publication notice identifies peer-reviewed accepted research but says edits remain before the final Version of Record. The journal edition declares no competing interests and carries CC BY 4.0. This check covered the abstract, notice, metadata, license and declarations; the substantive evidence remains the earlier preprint reading, without a fresh regression/code validation. Peer review does not change the observational-causality caveats.

### Checked facts and source qualifications

- npj Artificial Intelligence publication14October2026; accepted2September2026. Exact text: "Published: 14 October 2026". (Article header; About this article lists Accepted:02September2026 and Published:14October2026.). As checked 2026-10-15; verified. ^c2add-20261015-4-f1
- Publisher calls this peer-reviewed accepted research with edits pending final Version of Record. Exact text: "peer-reviewed, accepted research". (Notice above Abstract). As checked 2026-10-15; verified. ^c2add-20261015-4-f2
- Journal competing-interests section declares none. Exact text: "The authors declare no competing interests.". (Ethics declarations / Competing interests). As checked 2026-10-15; verified. ^c2add-20261015-4-f3
- Journal edition isCCBY4.0; all three authors affiliatedMIT. (Rights and permissions; Authors and Affiliations). As checked 2026-10-15; verified. ^c2add-20261015-4-f4

The journal DOI helper returned HTTP404 on October15. Journal bibliography is page-confirmed and remains marked pending for registry completion; the earlier arXiv bibliography is retained in the original provenance. No substantive journal-body revalidation is implied.

### Primary routes checked

- https://www.nature.com/articles/s44387-026-00159-2 — Cookie/client-challenge route
- https://www.nature.com/articles/s44387-026-00159-2?error=cookies_not_supported&code=0ffba9df-cf3f-4d9b-971a-a2149d5b — Publisher article page readable by browser and helper

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed helper for 10.1038/s44387-026-00159-2 again returned HTTP 404 from doi.org. Frontmatter uses bib: page after checking the actual primary document/page in this session: npj Artificial Intelligence publisher article header, three-author byline, 14 October 2026 issue date, DOI and CC BY 4.0 notice. This supersedes the earlier pending flag; the journal/DOI retraction check remains unresolved. No scientific claim was revalidated in this metadata pass.

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2602.07238. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://www.nature.com/articles/s44387-026-00159-2". Previous issued field: "2026-10-14". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-260207238


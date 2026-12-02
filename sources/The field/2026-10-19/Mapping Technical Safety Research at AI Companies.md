---
type: "source"
kind: "report"
title: "Mapping Technical Safety Research at AI Companies: A literature review and incentives analysis"
author: ["Delaney, Oscar","Guest, Oliver","Williams, Zoe"]
issued: "2024-09-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2409.07878"
arxiv: "2409.07878"
bib: "verified"
tier: 1
license: "CC BY 4.0 (arXiv edition)"
accessed: "2026-10-19"
areas: ["The field"]
topics: ["AI safety field size and research-output measurement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mapping Technical Safety Research at AI Companies: A literature review and incentives analysis

**Provenance.** Read the corrected arXiv v2 report, finalized September 25, 2024: executive summary, methods and relevant category discussions; a parallel reader read all category discussions and prospects. [Official IAPS landing page](https://www.iaps.ai/research/mapping-technical-safety-research-at-ai-companies). Found through the Singapore report's Delaney reference and the Shallow Reviews' linked taxonomies. Frontmatter uses first arXiv deposit date; this note uses the corrected edition, not v1.

**Who is behind it.** IAPS researchers Oscar Delaney, Oliver Guest and Zoe Williams, respectively identified as research assistant, research analyst and acting co-director (cover). A policy/strategy institute's literature review plus qualitative incentives analysis, aiming to inform non-company actors about research gaps. It does not claim its low-publication categories necessarily have the highest intrinsic promise.

## Facts
- The corrected study says "Our final dataset had 80 papers" (p.8), associated with Anthropic, (Google) DeepMind or OpenAI, published January 2022–July 2024. Original paper count, not people, money or all internal effort. ^f1
- Company association means publication on its website or "the first author" listing the affiliation (p.7). Websites were reviewed manually; arXiv candidates were filtered by date, title terms and affiliation and manually screened (pp.7–8). Original selection method. ^f2
- For papers spanning categories, "we picked the single best fit" (p.8). Original assignment rule: counts partition the selected papers, not researchers' work. Nine of the eleven categories contain papers. ^f3
- The category headings report 31 papers on improving human feedback (p.10), 19 on mechanistic interpretation (p.12), and 10 on robustness (p.13); each heading labels the unit "papers". Original corrected counts within the 80-paper dataset. Checked from substantive headings, not table alignment. ^f4
- The multi-agent section warns that its zero count "underrepresents" company work (p.26), citing excluded DeepMind work and selection limitations. Original method caveat, September 2024; zero included papers does not establish zero researchers or zero relevant projects. ^f5

## Views
- Authors tentatively expect weaker commercial incentives for model organisms of misalignment, multi-agent safety and safety by design, reasoning from reputation, regulation and product usefulness (pp.29–30). These are qualitative incentive forecasts, not measured causal effects or an agenda ranking by promise. ^v1
- They suggest public/philanthropic/academic actors may be needed where company incentives are weak, while leaving broader benefits, harms and institutional suitability outside the study's main scope (pp.6,29–30). ^v2

## Summary
The review constructs eleven categories from prior agendas and consultation, then places each selected company paper into one best-fit category. The three largest categories are human-feedback methods, mechanistic interpretation and robustness. Other branches include safety evaluation, power-seeking behavior, honesty, design-based guarantees, removal of dangerous knowledge, simplified examples of misalignment, multi-agent safety and controlling an untrusted system. Those labels are useful for organizing company publications, but differ from the overlapping agenda units in the Shallow Reviews.

The empirical result is a distribution of selected published papers. It excludes unpublished work, non-paper outputs and some relevant papers that fail website, first-author or keyword criteria. Publication incentives also differ by approach. The discussion of excluded multi-agent work is especially important: the authors explicitly know of substantial relevant activity despite no included papers in that category. Thus this map can identify visible publication patterns but cannot establish staffing gaps unaided.

The second part assesses incentives separately, using a qualitative model of reputation, regulatory obligations and commercial usefulness. The authors use this to forecast where company work might grow or remain limited. It should remain an attributed argument rather than a fact about actual future allocations. Version control matters: code errors omitted papers in v1, and the corrected document still retains an inconsistent company-specific interpretation count. The linked dataset would need checking before reusing that breakdown.

## Key numbers
80 selected papers, three companies, January 2022–July 2024; eleven categories with nine nonempty; largest category counts 31, 19 and 10 from substantive headings (f1–f4). No worker or dollar denominator.

## Methods and limits
Manual screening/classification, with an LLM classification check disclosed in n.12. v2 corrects missed arXiv papers (p.2 n.1). A sentence on p.13 retains 12 of 17 for Anthropic interpretability despite the corrected 19-paper category; this note does not use that company breakdown. Numeric tables were not visually aligned; no percentages are transcribed from them. Counts above come from the substantive headings. [[Expert Survey - AI Reliability and Security Research Priorities]] is a later judgment survey, not a replication.

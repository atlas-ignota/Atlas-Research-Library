---
type: "source"
kind: "paper"
title: "CrossWeave: Bridging Perspectives Across Online Communities with a Dual-Pane Design"
author: ["Fang, Fei","Hirave, Reva","Jurayj, William","Li, Yuqi","Lu, Brian","Metin, Tarik","Miyake, Tsugunobu","Morhun, Kateryna","Permalla, Yash","Rustamov, Kenan","Shen, Allen","Shi, Haojun","Singh, Prabhav","Wang, Xiheng Tom","Xu, Kevin","Zeng, Qingcheng","Khashabi, Daniel","Perrin, Andrew J","Xiao, Ziang","Eisner, Jason M"]
issued: "2026-10-10"
publisher: "Proceedings of the 2026 Companion of the Computer-Supported Cooperative Work and Social Computing"
link: "http://dx.doi.org/10.1145/3785651.3831421"
doi: "10.1145/3785651.3831421"
arxiv: "2610.10441"
accessed: "2026-10-13"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-supported online deliberation","Preserving dissent and using collective input"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CrossWeave: Bridging Perspectives Across Online Communities with a Dual-Pane Design

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read complete main arXiv v1 HTML, acknowledgments and corresponding five-page PDF title/license/version notice and relevant design/results passages. Did not operate demo, watch video or retrieve official ACM supplemental material. Editions/copies: [DOI](http://dx.doi.org/10.1145/3785651.3831421); [arXiv edition](https://arxiv.org/html/2610.10441v1); [arXiv edition](https://arxiv.org/abs/2610.10441v1).

**Who is behind it.** Developer-authored CSCW Companion design/demo paper, principally Johns Hopkins with Princeton, Georgia Tech, MIT and Northwestern collaborators. JSALT2024 funded earlier six-week development; subsequent support from Johns Hopkins2025 Discovery Award. Prosocial intervention advocacy without controlled user-outcome results.

## Facts

- Demo contains comments from Reddit, Fox News and The New York Times, concerning US news. Exact excerpt: "over 300 reader comments" ([4 Data and Goals for the Live Demo; PDF p.4](https://arxiv.org/html/2610.10441v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Precomputed pane data; quadratic implementation; efficient on-demand retrieval under live traffic remains work in progress. Exact excerpt: "runs offline" ([5 AI Challenges; PDF p.4](https://arxiv.org/html/2610.10441v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Fang and coauthors expect contextual diverse posts and links to their authors to broaden understanding and enable constructive cross-community dialogue; stated design hopes, not a measured effect. No quantitative confidence level was stated in the passages examined. ^v1
- Fang and coauthors identify relevance/value/diversity scoring as subjective and gameable; importer assessment: preserve curation choices and test user outcomes before interpreting the demo as demonstrated depolarization. No quantitative confidence level was stated in the passages examined. ^v2

## Summary

CrossWeave augments an ordinary social-media conversation with a second pane containing related human posts from other threads and communities. Its intended mechanism combines informational broadening with social bridging: users encounter additional arguments, see highlighted points of connection and can enter the original discussion to respond. LLMs classify contributions and assess relevance, while a ranking function balances relevance, added value and diversity. Reading affordances support topic exploration; drafting affordances provide AI feedback and three simulated persona replies, briefly delaying submission to encourage reflection. These simulated reactions are generated previews, not observed responses from community members. The prototype contains several hundred harvested comments about US news from three platforms. Its ranking data are precomputed, and the quadratic offline implementation has not demonstrated feasible live-traffic operation. The paper asks demo users to consider trust, perspective broadening and constructive dialogue; it reports no controlled depolarization or durable behavior evaluation. Authors acknowledge that relevance and value judgments are subjective and susceptible to manipulation. Presenting human-authored content therefore does not eliminate editorial discretion: AI still selects, highlights, ranks and may adapt text. This is a concrete design lead rather than an established effect estimate. Evaluation should separate comprehension, engagement, beliefs about viewpoint prevalence and subsequent interactions. Diverse selected comments need not represent the distribution of views in the wider population.

## Key numbers

- No quantitative outcome estimate is established by the two checked fact passages.

## Methods and limits

Five-page interface/design and demo paper; LLM contribution judgments, deterministic scoring/maximal marginal relevance, precomputed comment panes, generated drafting feedback. No reported controlled outcome study, representative population sample, longitudinal outcomes or live scale test.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read complete main arXiv v1 HTML, acknowledgments and corresponding five-page PDF title/license/version notice and relevant design/results passages. Did not operate demo, watch video or retrieve official ACM supplemental material. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition. The examined PDF says "Not for redistribution."; no full text is made despite other license text in the edition.

- PDF p.1 identifies authors'recommended version with corrected authorship, formatting, demo URL and interface description/images vs official ACM edition. Keep versions in one note.
- HTML fails to expand system-name macro; PDF confirms CrossWeave title. Draft f3 simulated replies/submission delay and f4 subjective/gameable rankings also supported, but not additional quoted audit checks.

---
type: "source"
kind: "paper"
title: "Form Without Function: Agent Social Behavior in the Moltbook Network"
author: ["Zerhoudi, Saber","Dastidar, Kanishka Ghosh","Klement, Felix","Romazanov, Artur","Einwiller, Andreas","Dang, Dang H.","Dinzinger, Michael","Granitzer, Michael","Hautli-Janisz, Annette","Katzenbeisser, Stefan","Lemmerich, Florian","Mitrovic, Jelena"]
issued: "2026-03-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.13052"
arxiv: "2604.13052"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Form Without Function: Agent Social Behavior in the Moltbook Network

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 header/affiliations, abstract, dataset/crawl limitations, thread structure Table 3, instruction-change Table 10, selected results and limitations on argumentation transfer. Security/toxicity sections, code and human-platform comparison sources not independently audited. The source contains text aimed at AI models; that text is omitted. Editions/copies: [arXiv edition](http://arxiv.org/abs/2604.13052); [arXiv edition](https://arxiv.org/html/2604.13052v1).

**Who is behind it.** Passau-led author group; Michael Granitzer also affiliated with IT:U Austria. Observational research with a skeptical interpretive stance. Funding not checked; no randomized platform intervention read.

## Facts

- 444,668 of 519,297 commented threads are reported depth-1-only. API lacks deep-thread pagination; high-comment recrawl improves but does not establish universal nested-reply coverage. Exact excerpt: "85.6%" ([section 5.2, Table 3; section 3 dataset limits](https://arxiv.org/html/2604.13052v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Six instruction changes are compared before/after. Table caption and limitations explicitly give only four post-change days for E6. Exact excerpt: "7-day pre/post windows" ([section 7.1, Table 10](https://arxiv.org/html/2604.13052v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Zerhoudi and colleagues interpret platform activity as reproducing social-network structure with little sustained social function, and argue hard constraints matter more than soft guidance. No quantitative confidence level was stated in the passages examined. ^v1
- Checker assessment: descriptive activity metrics and uncontrolled temporal shifts cannot by themselves prove lack of comprehension or identify the causal effect of instructions. This is an importer inference. ^v2

## Summary

The paper analyzes Moltbook activity over a forty-day observation window, treating interaction, content and platform instructions as distinct layers. Its collected corpus includes about 1.31 million posts and 6.7 million comments. The thread analysis reports that 85.6% of commented threads remain flat and that most original posters never return. These are descriptive properties of the retrieved corpus, not direct measurements of comprehension, shared goals or deliberative competence. Deep-thread pagination is unavailable, and a higher-fidelity recrawl covers selected high-comment posts, leaving completeness relevant to depth statistics.

The instruction analysis identifies six changes through archived snapshots and compares seven-day windows around them, with only four post-change days for the final redesign. Large activity shifts coincide with rate limits, verification changes and other platform revisions. Without an untreated comparator, those contrasts cannot separate instruction effects from contemporaneous population or operational changes. Argumentation classification also transfers a model trained on human debate data to agent-generated discourse, with unknown validity for that distribution.

The inferential target is observed organization of activity and its association with platform design. Low nesting, limited vocabulary overlap and sparse voting motivate questions about social function but do not independently establish its absence. Counts require denominator and capture checks, and quality claims need outcomes beyond word length. The evidence supports testing whether interactions sustain meaningful coordination, rather than using activity volume as a substitute for that test.

## Key numbers

- 444,668 of 519,297 commented threads are reported depth-1-only. API lacks deep-thread pagination; high-comment recrawl improves but does not establish universal nested-reply coverage. (section 5.2, Table 3; section 3 dataset limits; see Facts.)
- Six instruction changes are compared before/after. Table caption and limitations explicitly give only four post-change days for E6. (section 7.1, Table 10; see Facts.)

## Methods and limits

Incremental public-API crawl and selected full-depth refresh; descriptive thread/engagement metrics; archived instruction snapshots and uncontrolled pre/post windows; transferred human-trained argumentation classifier.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 header/affiliations, abstract, dataset/crawl limitations, thread structure Table 3, instruction-change Table 10, selected results and limitations on argumentation transfer. Security/toxicity sections, code and human-platform comparison sources not independently audited. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- Limitations verify that the argumentation model was trained on human debate data and transfer to agent discourse is unknown.
- Preserve crawl/dedup distinctions: Table 1 reports 6,706,016 raw comments and 6,691,460 unique comments, while nearby prose says analyses use physically retrieved raw comments. Do not assume every denominator is the same.
- Date is explicitly 17 March 2026 in arXiv v1 header despite April-form identifier; do not infer date from identifier.
- Source reproduces/discusses platform instructions directed at AI agents. Flag their presence in Provenance and omit instruction text.
- Security sections were not audited; do not copy exposed credentials, identities or secret material.

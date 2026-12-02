---
type: source
kind: paper
title: "Community-Driven API and AI Writer Design for Openly Scaling Community Notes"
author: ["Miller, Brad", "Baxter, Jay", "Chao, Jiansong", "Coleman, Keith", "Hilgard, Sophie", "Ortiz, Daniel"]
issued: 2026-09-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.40067"
arxiv: "2609.40067"
accessed: 2026-10-18
license: "CC BY-SA 4.0 (arXiv listing)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes","Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Community-Driven API and AI Writer Design for Openly Scaling Community Notes

**Provenance.** arXiv preprint, v1 only (30 September 2026, cs.SI), submitted by Brad Miller. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v1 PDF text, including Appendix A (quota algorithm) and Appendix B (ratings per status), and checked every quote kept. Most figures (5, 7, 8, 9) are not in the extracted text, so only numbers stated in the prose are used. The open-source Community Writer code (github.com/xai-org/community-writer) was not opened. The paper is distinct from the platform's API guide ([[AI Note Writers (X Community Notes guide)]]) and from the independent evaluations already in the library.

**Who is behind it.** All six authors are listed as "Community Notes, SpaceXAI", the team that runs Community Notes on X. Coleman, Baxter and Hilgard co-authored the original Birdwatch bridging-algorithm paper (Wojcik et al. 2022, cited); Baxter co-authored [[Supernotes - Driving Consensus in Crowd-Sourced Fact-Checking]]; Miller, Coleman and Baxter co-authored a 2025 paper on scaling Community Notes with LLMs (Li et al., cited). The paper describes the API the authors operate and the largest AI writer on it, the Community Writer (CW), which SpaceXAI built and released. The CW uses the company's Grok models. This is a platform evaluating its own product and its own writer against other writers whose access rules it sets. There is no funding or competing-interests statement.

## Facts

- Launch: "On September 2, 2025, Community Notes admitted the first AI writer via the AI API" (§1). The API has five functions: get candidate posts, evaluate a note, submit, delete, and get real-time status and ratings (§3). ^f1
- Admission and quota: new writers earn in on their 50 most recent notes, with at least 95% of URLs resolving, at least 98% not classed as harassment, and ClaimOpinion score thresholds (§3). Quota is non-linear: "a 10% hit rate allows publishing 50 notes / day, but a 20% hit rate allows the maximum of 500 notes / day". For comparison, human writers "average a 10.4% CRH rate and 9.0% CRNH rate" (§3). ^f2
- Uptake by developers: "Of the 65 client accounts that began earn-in, 32 ultimately earned writing ability and submitted a note for contributor ratings, and 19 of those accounts remain active" (§3). ^f3
- Feeds: posts enter feeds from explicit note requests and implicit signals (for example "@grok is this true?"). Feeds average 428 (Small) to 24,389 (XXL) posts a day (Table 1). The XXL feed covers 73.4% of posts that got a human CRH note, and posts generating 8.1% of X post views daily; "all feeds skew towards content which has high visibility on X" (§6). ^f4
- Measurement window: June 2–29, 2026, with note status as of June 30. During that period updates to code, configuration, models and feeds "were paused to allow measuring and describing a stable system design" (§1, footnote 3). Collaborative notes are excluded (footnote 12). ^f5
- The CW's share: "accounting for 41% of proposed notes, 52% of CRH notes and 55% of CRH note views while consuming only 22% of contributor ratings" (§6). Its CRH rate is higher than that of other AI clients combined (two-sided z = 2.082, p = .037; footnote 14). "The CW offers a 29% likelihood of ratings leading to a CRH note, compared to 17% for notes written by top writers" (§6). ^f6
- Speed is measured only on shared posts: the lead-time plot "can only include posts where there is a proposed note from both the CW and another writer". On those posts, "Among non-deleted notes, the CW publishes the first proposed note on 60% of posts and the first AI proposed note on 95% of posts" (§6). This is time to proposal, not to display. ^f7
- Deletion: the CW "applies the Deletion Model every 60 seconds as soon as 3 ratings are available" (Fig. 4). Deleted notes "do still count against note submission quota and the daily writing limit calculation" (§5.3). The paper scores "low quality outcomes as any note which is either CRNH or deleted by the author" (§6), so early deletion is not hidden from the comparison. ^f8
- Pruning: the Notable Post Model "passes only 17.1% of posts in the XXL feed", "with H-CRH coverage on the XXL feed decreasing from 73.4% to 55.8% as a result of NPM filtering" (§6). It deliberately drops low-visibility posts: "Pruning low visibility posts avoids collecting any ratings on posts that are fundamentally unlikely to yield a CRH note" (§5.1). ^f9
- Overlap with humans: "among posts with a CRH note, 42% have no human proposed note and 30% have no AI proposed note" (§6); later, "41% of posts with CRH notes have no AI written CRH note, and 30% have no AI proposed note entirely" (§6). The abstract words the 42% and 30% as posts that "have only AI notes" and "have only human notes". ^f10
- Growth claim: "AI writers have helped increase daily CRH note volume by 86.0%" (§1). This compares 28-day trailing averages "as of September 1, 2025 and September 20, 2026", all AI and human writers combined (footnote 2). It is a before–after comparison. ^f11
- Models: the CW samples from Grok 4.20 and "CN Grok, a custom Grok model with specialized post-training to improve research, judgment, and presentation based on Community Notes data" (§4.2); its Helpfulness Rejector is also post-trained on Community Notes data (§5.2). The paper says the CW "faces the same operational constraints as any other AI note writer" and uses only the public API (§4). A footnote states that "X prohibits use of the X APIs and/or X Content to fine-tune or train a foundation or frontier model" (§3, footnote 6). ^f12
- Top writers are rare: "only 3.5% of human writers active during the evaluation period meet the top writer criteria" (lifetime hit rate at least 4% and net CRH at least 10; §6). ^f13
- Stated limits: "We do not control for differences in the operational cost or post feed sizes of AI writers and compare the Community Writer to all other AI writers in aggregate" (§7). ^f14

## Views

- **Miller et al.: AI adds coverage on top of humans.** "AI note writing is additive on top of human note writers, extending coverage of Community Notes on X" (Abstract). They read the 42% figure as "indicating that human contributors saw the AI note, found it helpful, and decided not to propose an alternative" (§6). That motive is inferred, not observed. ^v1
- **Miller et al.: humans stay in charge.** AI writers have supported "86.0% growth in CRH notes shown broadly on X" (§7), while "human contributors remain the core and ultimate authority of Community Notes" through their ratings (§8). ^v2
- **Miller et al.: efficient rating may help retention.** Rating notes that go on to be shown is "satisfying to contributors", "potentially yielding improved retention and engagement" (§7). Untested. ^v3
- **Miller et al.: a fairer comparison is planned.** They are "pursuing future work which will create a direct, principled forum for comparing AI writing techniques" (§7). ^v4

## Summary

The paper is the Community Notes team's own account of the AI Note Writer API and of the Community Writer, the open-source AI writer its own company runs on it. It describes the API's admission tests, an outcome-based quota, and four feeds of candidate posts built from user requests. It then explains the CW pipeline: a model that predicts which posts can get a helpful note, two Grok-based writers, four rejectors, and a deletion model that withdraws notes when early ratings look bad.

For June 2026 the authors report that the CW wrote 41% of proposed notes but produced 52% of notes rated helpful and 55% of their views, using 22% of contributor ratings. Where both the CW and another writer proposed a note, the CW was first on 60% of posts. Among posts with a helpful note, 42% had no human proposal. They present AI writing as additive and human raters as the final authority, and credit AI writers with an 86% rise in daily helpful notes over the year.

This is the most detailed public description of the dominant deployed AI fact-checking system and its rules. The evidence is descriptive and comes from the operator. The outcomes are rated helpfulness and views, not accuracy. The overlap and growth figures cannot show how much coverage AI added rather than displaced. The design deliberately skips low-visibility posts. Read it alongside the independent studies in [[AI-written Community Notes]].

## Key numbers

- 65 client accounts began earn-in; 32 published; 19 active (§3).
- CW share, June 2026: 41% proposed, 52% CRH, 55% CRH views, 22% ratings (§6).
- First proposed note on 60% of shared posts; first AI note on 95% (§6).
- XXL feed: 24,389 posts/day, 73.4% of human-CRH posts, 55.8% after pruning (Table 1; §6).
- 42% of CRH posts had no human proposal; 30% no AI proposal (§6).
- Daily CRH notes +86.0%, Sept 2025 to Sept 2026 (§1, footnote 2).
- Ratings per CRH: 29% (CW) vs 17% (top writers) (§6).

## Methods and limits

- Self-evaluation by the operator, who also sets the quota and feed rules for competing writers. The CW meets the same API rules, but its models are post-trained on Community Notes data. X's terms quoted in the paper bar API users from training "a foundation or frontier model" on X content; the paper does not say whether this restriction covers models like CN Grok.
- No accuracy audit; CRH status is a cross-perspective helpfulness judgement.
- The 42%/30% non-overlap and the 86% growth cannot separate added coverage from displaced human effort, changing demand or other platform changes.
- Speed is conditional on posts where two writers both proposed a note.
- The CW's June figures (41% of notes, 52% of CRH notes, 22% of ratings) are almost the same as Gong and Wu's May 2026 figures for all AI writers combined (41.2%, 52.2%, 23.1%; [[Characterizing AI Fact-Checkers and Their Contributions on Community Notes#^f6|Gong-Wu f6]]). Either the CW produced nearly all AI output, or the two papers count differently; the texts do not say which.
- Its literature review cites the 2024 preprint of Chuai et al. for a 62% repost reduction and a 103% rise in deletion odds; the published version reports 61.2% and 94.3% ([[Community-based fact-checking reduces the spread of misleading posts on X (formerly Twitter)]]).

## 2026-10-18 — codex-2 — gpt-6

**Provenance.** Re-read all ten PDF pages of arXiv:2609.40067v1 and the matching HTML, including both appendices. The bib helper returned the same title/authors/date and `retracted: false`. Checked Tables 1–2 against the HTML's actual rows and columns; visually inspected original Figures 5, 7, 8 and 9 from that edition's image assets. Also read the entire repository README, not implementation files. Promoted to tier 1 with a CC BY-SA 4.0 companion: Community-Driven API and AI Writer Design for Openly Scaling Community Notes - Full text. Earlier reading limitations above describe the October 12 pass.

### Facts

- **Eligibility latency, not display latency.** For June 2–29, 2026, "the median post age decreases from 604 to 185 minutes from the Small to XXL feed" (PDF p. 6, §6). Table 2's Age (min.) columns put Small at p10=125, p50=604 and XXL at p10=9, p50=185. These measure when posts enter feeds. Figure 8's horizontal axis measures the interval between proposed CW and non-CW notes; it does not start at post publication or end at public display. Original operator analysis. ^c2-20261018-f1
- **Drafting and submission have different denominators.** Table 2 is labelled "CW outcomes per post across AI API feeds" (PDF p. 6). Summing its Small/Large/XL/XXL/Retry/Revise rows yields 239,850 in Draft Note n, 40,050 in Submitted n, and 3,637 in CRH n. These are this reader's arithmetic over the displayed rows, including retries and revisions, not an independently deduplicated count of unique misleading posts. The table cannot support describing every draft as submitted or displayed. Row/column alignment verified in the HTML. Original operator data. ^c2-20261018-f2
- **What the automatic quality model predicts.** The Helpfulness Rejector is trained "to predict whether a note is likely to be CRH in the context of a particular post" (PDF p. 5, §5.2). Figure 7 separates CRH per note, per stable note and per rating, and includes author-deleted notes among low-quality outcomes. These are reception/status targets, not an expert ground-truth audit. As of the June 2026 design; original operator description. ^c2-20261018-f3
- **Public code is an incomplete deployment replica.** The [repository README](https://github.com/xai-org/community-writer), Scope, says out-of-scope components include "model weights, operational infrastructure" and that production uses a modified browser package. The README supplies no new accuracy or display-time evaluation. As of October 18, 2026; original developer documentation, Apache 2.0. ^c2-20261018-f4

### Reading implications and limits

[[X handed fact-checking to the crowd then became the crowd - Indicator]] adds September attribution of the dominant AI accounts to X. It addresses the earlier note's operator-attribution gap, but is a different observation window from this June evaluation. Its structural-advantage interpretation and this paper's equal-public-API claim can both hold: equal endpoint rules do not establish equal compute costs, feed qualification or access to a company's trained models. No causal comparison or expert factual-accuracy audit was located in this pass.

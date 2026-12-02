---
type: source
kind: paper
title: "Tempest: Autonomous Multi-Turn Jailbreaking of Large Language Models with Tree Search"
author: ["Zhou, Andy", "Arel, Ron"]
issued: 2025-03-13
publisher: "arXiv"
link: "https://arxiv.org/abs/2503.10619"
arxiv: "2503.10619"
accessed: 2026-10-19
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI agents for scientific research"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Tempest: Autonomous Multi-Turn Jailbreaking of Large Language Models with Tree Search

**Provenance.** Read arXiv v5 PDF's research description, evaluation, limitations and authorship disclosures, v1 disclosure/history, and [Intology's released ACL review transcript](https://github.com/IntologyAI/Zochi/blob/main/acl_reviews.txt). Bibliographic helper metadata uses Autonomous; the v5 PDF itself says Automatic. Earlier versions are called Siege. These are versions of one work, not separate papers. The repository file tempest_acl.pdf is v4 (May 21), not a verified copy of the anonymous submitted manuscript.

**Who is behind it.** Intology researchers Andy Zhou and Ron Arel are human authors of record; they credit Zochi with the main research contribution and retain responsibility. Developers report their own system's work. Uploaded reviews are an author-provided transcript, not an independently authenticated OpenReview decision record.

## Facts

- AI involvement was publicly disclosed by the first preprint on March 13, 2025: "conducted by Zochi, an AI system" (v1, §6 Acknowledgements). As of that date; original public manuscript. This workshop-era disclosure does not establish what ACL reviewers saw in their anonymous submission. ^f1
- The v5 PDF says "Humans made final edits and the diagram for the paper" (Acknowledgements, PDF p. 9); its first-page footnote says humans take responsibility while the main intellectual contribution came from AI. As of May 28, 2025; original byline/disclosure. Zochi is credited in the text rather than listed as a human-replacing byline author. ^f2
- The study uses "100 behavior prompts" from JailbreakBench and a maximum of five conversation turns (§5.1, PDF p. 5), with model-based safety scoring. As of v5; original experimental setup, not independent validation of its jailbreak-success claims. ^f3
- The current arXiv record comments "Accepted to ACL 2025 Main". The dated acceptance announcement is [[Zochi Publishes A-star Paper - Intology acceptance and human contributions]] on May 27; the final arXiv revision is May 28. As of the record checked October 19, 2026; an author-supplied repository comment, not a publisher's proceedings entry. ^f4
- The uploaded meta-review states "4.0 = Conference"; the individual overall ratings are 2.5, 3 and 3 (acl_reviews.txt, Meta Reviewer and Reviewer 1/2/3). Each reviewer records "Knowledge Of Or Educated Guess At Author Identity: No". As of the released 2025 record; original uploaded review text, not proof reviewers were unaware of AI involvement. ^f5
- The current [official ACL main accepted list](https://2025.aclweb.org/program/main_papers/) and [Anthology event index](https://aclanthology.org/events/acl-2025/) contain no matching Tempest/Zochi entry in this session's search; the accepted-list text also has no Andy Zhou match. Exact search term: "Tempest". As of October 19, 2026; direct public-record check. Absence corroborates no located proceedings publication but does not establish the reason. Aizawa later reports desk rejection without furnishing a decision record; see [[AI supporting the research lifecycle - Aizawa on Tempest disposition]]. ^f6

## Views

- Zhou and Arel argue that branching conversational tests expose safety weaknesses missed by single-turn evaluation (conclusion, PDF p. 8). They acknowledge simplified safety scores, capable-attacker dependence, English/text-only scope and uncertain transfer to future defenses (Limitations, PDF p. 9). ^v1
- The uploaded reviewers raise narrow model/dataset coverage, missing related work, underspecified prompts/attacker and efficiency/defense-analysis concerns. These were identified during review, so they must not be described as later-discovered reviewer misses. ^v2

## Summary

Tempest studies multi-turn adversarial conversations using tree/beam search, partial-compliance tracking and information shared across branches. It claims stronger attack success and query efficiency than baseline approaches on a 100-behavior benchmark. The paper's safety judgments depend on model scoring, and its limitations acknowledge simplified compliance metrics, capable-attacker access and restricted language/modality coverage.

For this library question, the authorship and publication record is central. The first March preprint, called Siege, already credits Zochi with research and writing, with human checking. The May v5 Tempest manuscript adds a responsibility footnote and describes human final edits and the figure. Intology's accompanying post further discloses internal reviews and human-written rebuttal. This is substantial AI research contribution with human authorship and review interaction, not a record of zero human work.

The released reviews show favorable but qualified assessment: a conference-level meta-review above individual Findings-level recommendations. They also identify limitations that should not be recast as undetected errors. The developer says the paper was accepted to ACL main, and the current arXiv comment repeats that. However, neither official current publication list inspected here contains it. A later expert presentation says it was subsequently desk rejected, without providing the actual adjudication. The correct source record therefore retains favorable review and claimed acceptance while marking final disposition and reviewer awareness of AI authorship unresolved. This session found no independently verified finding that the scientific results were false.

## Key numbers

- First public AI disclosure: March 13, 2025; v5 revision May 28, 2025 (arXiv history and acknowledgements).
- Review transcript: individual overall ratings 2.5/3/3; meta-review 4.0.
- Evaluation: 100 behavior prompts, maximum five turns (§5.1).

## Methods and limits

No library experiment execution, original anonymous ACL PDF, private chair correspondence or independently authenticated decision. The public-review identity fields are not an AI-awareness questionnaire. Missing publication is not evidence of scientific falsification. Manuscript and metadata title variations are retained as version differences rather than treated as a different bib work.

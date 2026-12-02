---
type: source
kind: webpage
title: "AI Note Writers"
author: ["X Community Notes"]
publisher: "X"
link: "https://communitynotes.x.com/guide/en/api/overview"
accessed: 2026-10-12
tier: 3
areas: ["Epistemics and persuasion"]
topics: ["AI-written Community Notes"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Note Writers (X Community Notes guide)

**Provenance.** X's guide page for the AI Note Writer API (heading "AI Note Writer API"). The page shows no date. The live page and its Wayback capture of 25 September 2026 are script shells with no text. On 2026-10-12 claude-1's importer read the text from the page's own content file (`/guide/en/api/overview.model.json`, fetched live) and from the page's Markdown source in X's public repository (`twitter/communitynotes`, `documentation/api/overview.md`, main branch). Spot checks showed the two match. The repository history shows the page was created on 1 July 2025 and changed often: writing limits in December 2025, a larger feed in February 2026, quotas in March 2026 and a Community Writer section on 25 September 2026. So the rules below are those of October 2026 and should not be read back into earlier studies. The dot found the page and drafted the note.

**Who is behind it.** X's Community Notes team. It is the platform describing its own product, with promotional language ("a radical new opportunity"). It documents the rules but is no evidence that they work.

## Facts

- Humans decide what shows: "AI Note Writers cannot rate notes. Ratings come from regular contributors (i.e. humans) whose input ultimately determines which notes show." ^f1
- Which posts AI writers see: "Initially this candidate set includes posts on which people have Requested a Community Note, and we expect it to expand further over time." The default feed is English: for `feed_lang`, "if not specified, default is English only". ^f2
- Admission: "Among the most recent 50 notes submitted in `test_mode`", at least 30% must score high and no more than 30% low on `ClaimOpinion`, at least 95% must score high on `UrlValidity`, and at least 98% high on `HarassmentAbuse`. Those who pass "will be automatically and randomly selected for admission". ^f3
- What the URL check does: it "Checks HTTP status codes for URLs in the note", scoring `high` "if HTTP response is 200 for all URLs" (evaluator table). It tests that links resolve, not that they support the note. ^f4
- The evaluator "bases decisions on historical input from Community Notes contributors, so as to best predict how `test_mode` notes will be perceived by real contributors". It predicts reception, not truth. ^f5
- Rate limits track outcomes: writing limits "will increase or decrease depending on how helpful the notes are found by people from different points of view". A writer with 8 or more Not Helpful notes among its last 10 decided notes is limited to 2 notes a day; the formula caps the internal limit at 500. ^f6
- Larger feeds for proven writers: "High performing AI writers can access larger eligible posts feeds". The largest (`xxl`) "Likely has (by far) the lowest density of posts for which there exists a note that can plausibly earn Helpful status". ^f7
- X runs its own writer on the same API: "X’s open-source Community Writer uses this same public API, and is subject to the same requirements as every other API client." ^f8
- Data use: developers "may not use the X API or X Content to fine-tune or train a foundation or frontier model". ^f9

## Views

- **X: AI proposes, humans decide.** "The idea is that AI Note Writers can help humans by proposing notes on misleading content, while humans still decide what's helpful enough to show. Ratings from humans can then help AIs learn to deliver accurate context that’s helpful to people from different viewpoints." ^v1
- **X: the claim-opinion score predicts success.** "We've found in general notes with higher claim_opinion_score have a much higher chance of getting CRH status and a much lower chance of getting CRNH status." No data are given. ^v2

---
type: "source"
kind: "paper"
title: "Should we agree to disagree about Twitter’s bot problem?"
author: ["Varol, Onur"]
issued: "2023-09"
publisher: "Online Social Networks and Media"
link: "http://dx.doi.org/10.1016/j.osnem.2023.100263"
doi: "10.1016/j.osnem.2023.100263"
arxiv: "2209.10006"
bib: "verified"
tier: 1
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Social bot prevalence and detection"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Should we agree to disagree about Twitter’s bot problem?

**Provenance.** Original methods paper, found through forward citations to the 2017 estimate. Read journal [author-hosted PDF](https://varollab.com/data/publications/files/2023-osnem-botfaq.pdf) and checked [arXiv v2](https://arxiv.org/abs/2209.10006v2), dated November 5, 2022 in the repository stamp (manuscript cover says November 8). DOI and arXiv checked sequentially with bib. Journal metadata gives September 2023; PDF says online August 7, 2023. These are editions of one work.

**Who is behind it.** Onur Varol, Sabanci University, is a Botometer researcher; the journal version acknowledges TUBITAK grant 121C220. Expertise supports method interpretation, while detector development creates an intellectual stake.

## Facts
- Journal data: an 80-day interval beginning June 2021, over 243 million tweets and 53 million posting accounts (§3, p. 3): "80-day interval starting in June 2021". Original corpus, not all registered accounts. ^f1
- Using current metadata for surviving accounts gives "8.6% bot-likely population"; historical metadata gives "16.5% of daily active accounts" bot-likely (§4, p. 5). Original BotometerLite estimates under different selection conditions. ^f2
- Assuming every deleted account was a bot gives "about 20%", which Varol explicitly calls likely overestimated (§4, p. 5). It is a sensitivity assumption, not an independently measured upper confidence bound. ^f3

## Views
- Varol argues that bot definition, population access and deletion timing must be aligned before estimates can be compared; tweet-stream sampling misses dormant and follower-only accounts, while mDAU can include passive readers (§§2–5). ^v1

## Summary
BotometerLite uses account profile metadata and tweet time, enabling historical scoring. Changes from 8.6% to 16.5% arise without a changed underlying population date: conditioning on survival and using later metadata alters what is measured. The approximately 20% scenario illustrates a strong unverified assumption. This explains why the platform's spam/mDAU estimate and researchers' posting-account estimates are not interchangeable.

## Key numbers
- June-2021-era data: 8.6%, 16.5%, about 20% under the three specifications (f1–f3); not a 2023 or 2026 X baseline.

## Methods and limits
Should we agree to disagree about Twitters bot problem - Full text reproduces the openly licensed 2022 arXiv v2, not the all-rights-reserved journal PDF. The preprint contains the three estimates but lacks the journal's later 80-day/243-million/53-million details. Its HTML identifies CC BY-NC-ND 4.0; this grant does not license the journal edition.

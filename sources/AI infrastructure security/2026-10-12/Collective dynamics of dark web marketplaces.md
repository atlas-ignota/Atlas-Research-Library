---
type: source
kind: paper
title: "Collective dynamics of dark web marketplaces"
author: ["ElBahrawy, Abeer", "Alessandretti, Laura", "Rusnac, Leonid", "Goldsmith, Daniel", "Teytelboym, Alexander", "Baronchelli, Andrea"]
issued: 2020-11-02
publisher: "Scientific Reports"
link: "http://dx.doi.org/10.1038/s41598-020-74416-y"
doi: "10.1038/s41598-020-74416-y"
arxiv: "1911.09536"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by/4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Darknet market takedowns and migration"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Collective dynamics of dark web marketplaces

**Provenance.** The item's starting paper. Read the published article and supplementary methods, Table S1 and Figures S5–S6 through the publisher and [City's published PDF](https://openaccess.city.ac.uk/id/eprint/23322/8/s41598-020-74416-y.pdf). [arXiv preprint](https://arxiv.org/abs/1911.09536), PMC7608591 and the IMEP crosspost are versions of this work, not independent evidence. Bibliography awaits `bib`; no shell fetching was attempted in this Codex lane. On 2026-10-12 the full-text pass checked f1–f6, v1, the Key numbers and the Methods-and-limits figures against the published PDF (City copy, printed pp. 1–8) and the publisher's Supplementary Information (11 pp.); all quotes, figures and locations match, and `bib` verified the bibliography (fields unchanged apart from link and licence form). The only change is added precision: f3 now gives the supplement page (SI p. 8), and a limits bullet records that the article's closure-reason counts (12 exit scams, 9 raids, p. 3) differ by one market from Table S1 (11 scams, 10 raids). Full text: Collective dynamics of dark web marketplaces - Full text.

**Who is behind it.** Mathematics, network science and economics researchers at City, DTU, Copenhagen, Oxford and the Turing Institute, with three Chainalysis affiliations. Chainalysis supplied the proprietary attribution and clustering on which the measurements depend. ESRC funded Baronchelli and Teytelboym; authors declare no competing interests. Vendor involvement matters to attribution uncertainty even though the paper does not read as product marketing.

## Facts

- The analysis covers 31 Bitcoin markets and "24 separate episodes" of closure, using June 18, 2011–July 24, 2019 transactions (Abstract; Methods). Original measurements, published 2020; Hydra's 2022 and Archetyp's 2025 shutdowns are outside this period. ^f1
- Aggregate traded-volume recovery is reported as mean nine days and "median: 3 days" using MACD (Resilience, article p. 4). This measures a rebound across markets, not the time a seized market stayed closed. Original, same dataset. ^f2
- Supplementary §S3/Fig. S6 (SI p. 8) reports 75% of closure events recovered in "less than 10 days"; the longest rebound was 69 days for Silk Road. Simultaneous closures are grouped into one event. Original, 2013–2019 closure analysis. ^f3
- Five days after closure, the median normalized returning-user statistic was 0.85: "median normalised value" (User migration, p. 4). It compares users active that day and during the preceding week, normalized to closure-day participation; it is not 85% of all customers returning. Original, same dataset. ^f4
- Migrants' median total exchanged volume was $3,882.9 against $387.2 for nonmigrants, approximately "10 times larger" (Who is migrating, p. 5/Fig. 5). These are all observed transactions involving the users, not solely purchases at the closed market. Original, same dataset. ^f5
- In the first week, "one marketplace absorbs" on average 66.1% ± 16.1 of migrant users; 4% migrated to multiple destinations (Coordination, p. 6). Migrants exclude users already trading at that destination before closure. Original, same dataset. ^f6

## Views

- ElBahrawy and colleagues attribute ecosystem resilience to coordinated migration by relatively active users. Destination choice is associated with market size and existing shared users, with Russian-language/geographic boundaries qualifying the size rule. The observational evidence supports the association; the paper does not identify a causal coordination channel or report confidence in a forecast. ^v1

## Summary

This paper moves the unit of analysis from one market to its surrounding ecosystem. A site's closure can be permanent while users and trading shift rapidly to markets that were already operating. The authors combine Bitcoin transaction histories with Chainalysis entity labels, then identify users whose first observed trade on another coexisting market follows their home market's closure. That definition deliberately excludes people already using the destination. The strongest migration results therefore concern newly observed cross-market activity, not every form of business continuity.

The aggregate volume series briefly falls after closures and then rebounds. The paper's frequently repeated nine-day mean and three-day median come from a MACD analysis, whose supplementary methods compare exponential moving averages over 12 and 26 weeks and a nine-week signal. The supplement describes a renewed upward change but does not clearly specify a literal return to the exact pre-closure dollar level.

Participation and turnover are also different outcomes. Returning-user activity remains below its normalized baseline five days later, while high-activity users disproportionately migrate. A preferred destination typically receives about two-thirds of migrants. Existing user overlap and language boundaries constrain where they go. Together, these results explain how large losses or departures at individual services can coexist with resilient aggregate turnover.

For rogue replication, the useful comparison is continuity through preexisting alternatives and persistent identities. The study does not measure autonomous recreation of servers, productive independent inference, defender investigation times, or extinction of an adversary. It pools police raids with scams and voluntary closures. Its mean recovery time cannot be assigned separately to AlphaBay or Hansa from the reported distribution, and cannot be extended to Hydra or Archetyp without newer evidence.

## Key numbers

- 31 markets; 133,308,118 transactions; 38,886,758 clustered entities; 8,377,478 direct market counterparties (Results, p. 3; ^f1). The 38 million figure includes the wider transaction network, not 38 million verified market customers.
- Nine-day mean, three-day median rebound; 75% under ten days; 69-day maximum (Resilience p. 4; supplement §S3/Fig. S6; ^f2–^f3).
- Returning-user statistic 0.85 at day five; 66.1% ± 16.1 concentration in one destination during week one (pp. 4, 6; ^f4, ^f6).

## Methods and limits

- Proprietary Bitcoin-address clustering has no entity-level ground truth and deliberately leaves uncertain addresses unnamed. Entities are not independently verified people; buyers and vendors are not separately classified here.
- The $4.210 billion sent-plus-received volume differs from $1.99 billion received by markets (Results p. 3). Neither is a direct audit of completed illicit purchases; incoming and outgoing movements should not be added as sales.
- MACD trend recovery, customer retention, supplier-network recovery and a site's reopening are separate endpoints. No controlled counterfactual isolates enforcement from scams, trends or concurrent shocks.
- Article p. 6's generic preference for the largest market is qualified by the detailed result: excluding Russian markets, the largest market is the top destination in 41% of cases, not every case.
- Closure causes are not cleanly separable: the article counts 12 exit scams, 9 raids and 3 voluntary closures (p. 3), while Supplementary Table S1 lists 11 scams and 10 raids (SI p. 5), and the recovery and migration results pool all three causes.

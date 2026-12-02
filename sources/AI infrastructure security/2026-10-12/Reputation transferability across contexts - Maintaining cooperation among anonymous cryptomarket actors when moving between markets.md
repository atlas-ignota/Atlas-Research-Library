---
type: source
kind: paper
title: "Reputation transferability across contexts: Maintaining cooperation among anonymous cryptomarket actors when moving between markets"
author: ["Norbutas, Lukas", "Ruiter, Stijn", "Corten, Rense"]
issued: 2020-02
publisher: "International Journal of Drug Policy"
link: "http://dx.doi.org/10.1016/j.drugpo.2019.102635"
doi: "10.1016/j.drugpo.2019.102635"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Darknet market takedowns and migration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Reputation transferability across contexts

**Provenance.** Primary empirical migration study found following Bayonet citations. A parallel reader read the Utrecht open copy and [IMEP's journal-text reproduction](https://imep.pubpub.org/pub/vwtp1kia/release/1); I checked the reproduction's sample, linkage method and conflicting coefficient reports. Journal issue: February 2020, volume 76, article 102635. `bib` (run 2026-10-12) confirms February 2020 and found no retraction; the licence it reports is Elsevier's text-and-data-mining licence, so the note keeps the article's CC BY-NC-ND 4.0 from the earlier reading. Elsevier's PDF route: https://www.sciencedirect.com/science/article/pii/S0955395919303482/pdf. Crosspost and [Utrecht PDF](https://research-portal.uu.nl/files/71071552/Reputation_transferability_across_contexts.pdf) are versions of the same work.

**Who is behind it.** Utrecht sociology and Netherlands Institute for the Study of Crime and Law Enforcement researchers studying trust and cooperation. NWO Talent Grant 406-15-106 supported the work; no conflict declared. Statistical inference from scraped reputational records, not interviews with buyers about their knowledge.

## Facts

- AlphaBay observations contain "7593 sellers", 2,419,628 feedback messages and 341,223 seller-week timepoints (Data and methods). Original; scraped June–July 2017 before the seizure, including prior history. ^f1
- Grams linked accounts through "PGP keys"; the Agora/Abraxas model includes 2,392 sellers, with migration indicator mean "0.53" (Data and methods; Table 1). Original observations of retained-key identities following their 2015 closures. ^f2
- Prior reputation is positively associated with same-identity migration: odds ratio "1.689", p<.001 (Appendix A1). Original model estimate, published 2020; association, not a randomized intervention. ^f3
- The analysis observes "38.2%" of historical AlphaBay listings; deleted items and vanished sellers are not fully represented (Data and methods). Original coverage disclosure, as of the 2017 crawl. ^f4

## Views

- Norbutas, Ruiter and Corten conclude that portable reputation gives experienced migrants an advantage and can help markets recover. A stable cryptographic identity lets cooperation span service failures. Their proposed recovery mechanism is supported by sales/reputation associations; no post-takedown duration or calibrated forecast confidence is estimated. ^v1

## Summary

Shutting a market removes its platform but may preserve an important asset: a vendor's recognizable identity and record of reliable dealings. This study tests whether successful sellers carry that asset to another market and whether it subsequently predicts sales. It links vendor accounts with public encryption keys recorded by Grams and models migration after Agora and Abraxas closed in 2015. A second panel compares weekly AlphaBay sales and reputational histories.

Sellers with stronger reputations and more past sales are more likely to remain recognizable elsewhere. About half the sampled Agora/Abraxas sellers are found with the same key in later accounts. Transferred reputation and sales history are associated with subsequent sales, giving established sellers an advantage over entrants who have no visible prior record. The authors propose that this portability allows cooperation and market power to outlast individual websites.

The study explains one source of resilience rather than measuring recovery after AlphaBay's own closure. Its AlphaBay data were captured before Bayonet. The source markets ended voluntarily or in an alleged exit scam, so the observed incentives differ from Hansa's covert police compromise. Its retained-key method also selects precisely the vendors whose reputations remain traceable. Sellers who change keys, disappear from scraped pages or use private identity proofs cannot be followed reliably.

The implication is that a takedown's lasting effect depends partly on what relationships and state survive. Portable reputation can lower the cost of reconstituting human commerce; losing it can impose friction. Whether rogue replicators need comparable reputation, customers or a trusted service ecosystem is a separate question. This paper provides no shutdown-time distribution, no proof of continuous trading by every matched account and no measure of physical deliveries. Quantitative effect sizes should also be checked against the source's own numerical inconsistencies before being reused.

## Key numbers

- 7,593 AlphaBay sellers; 2,419,628 feedback messages; 341,223 seller-weeks (Data and methods; ^f1).
- 2,392 Agora/Abraxas sellers; 53% retained-key migration (Table 1; ^f2).
- Prior-reputation odds ratio 1.689 for migration, p<.001 (Appendix A1; ^f3).
- 38.2% of historical listings recovered, with more complete coverage for recent listings (Data and methods; ^f4).

## Methods and limits

- Multilevel longitudinal regressions use feedback as a sales proxy. Account/key matches are not independent proof of physical identity or completed delivery.
- Selection through surviving listings and retained keys can bias migration and success estimates. Seller motives and buyer recollection of old reputation are inferred.
- Results prose reports a previous-reputation incidence-rate ratio of 1.198, while Appendix A2 M5 reports 1.138. The direction is consistent; the precise effect size remains unresolved.

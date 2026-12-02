---
type: source
kind: paper
title: "Identifying key players in dark web marketplaces through Bitcoin transaction networks"
author: ["dos Reis, Elohim Fonseca", "Teytelboym, Alexander", "ElBahrawy, Abeer", "De Loizaga, Ignacio", "Baronchelli, Andrea"]
issued: 2024-01-29
publisher: "Scientific Reports"
link: "http://dx.doi.org/10.1038/s41598-023-50409-5"
doi: "10.1038/s41598-023-50409-5"
arxiv: "2306.09485"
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

# Identifying key players in dark web marketplaces through Bitcoin transaction networks

**Provenance.** Primary follow-up to ElBahrawy's aggregate migration paper, found searching for longer-lived Bayonet effects. A parallel reader read the published [City PDF](https://openaccess.city.ac.uk/id/eprint/32427/1/s41598-023-50409-5.pdf); I checked its multiseller, multibuyer and classification-limit passages. The arXiv preprint is another version of this work. On 2026-10-12 the full-text pass checked f1–f5, v1 and the Key numbers against the published PDF (City copy, printed pp. 1–14), and `bib` verified the bibliography (author name form, full date 2024-01-29); corrections: f2's location now separates the text (p. 5) from Fig. 4 (p. 6); "only two survive" in f3 and Key numbers referred to links between markets but in the paper counts the multisellers themselves at the end of Q2 2018 (p. 6), so f3 now quotes the multiseller-network passage ("almost vanished", p. 7) separately and both locations are corrected; f4's locations were made specific (pp. 7–10, Figs. 6–8); the Summary's statement that seller incomes became more concentrated after Bayonet is not in the paper and was replaced with its median-income finding (p. 6). Full text: Identifying key players in dark web marketplaces through Bitcoin transaction networks - Full text.

**Who is behind it.** Network-science, mathematics and economics researchers at City, Oxford and the Turing Institute, with Chainalysis and PayPal affiliations. Chainalysis preprocessing supplies entity labels and transaction histories; the Turing Institute supported the research partly through a PayPal gift. Authors acknowledge attribution uncertainty and declare no competing interests.

## Facts

- The dataset covers about "40 million" Bitcoin transactions involving 31 markets, June 2011–February 2021 (Abstract; Methods). Original measurements, published 2024; excludes Hydra's 2022 closure. ^f1
- After July 2017 Bayonet, multiseller counts experienced the "largest drop"—99% by the end of Q1 2018—and remained low while other seller categories partly recovered (Multihomers and categories, p. 5; Fig. 4, p. 6). Original longitudinal classification; not a count of arrested or permanently retired people. ^f2
- In the multiseller network, links between markets "almost vanished" after Bayonet, a change that "persists until the end of the observed period" (Multiseller network, p. 7; Fig. 6, p. 8); the multisellers themselves fell until "only two survive by the end of the second quarter of 2018" (Multihomers and categories, p. 6). Original, through February 2021. ^f3
- The multibuyer network had "fully recovered by 2019"; seller-to-seller links recovered during 2019–2020 (Multibuyer network, p. 7, Fig. 6, p. 8; Seller-to-seller network, pp. 8–9, Figs. 7–8, pp. 9–10). Original, same period; recovery refers to these different network structures. ^f4
- Entity and role assignment have "no ground truth for validation" (Discussion, p. 12). Sellers are inferred conservatively from transaction behavior; the remaining entities are treated as buyers. Original methodological disclosure, 2024. ^f5

## Views

- Fonseca dos Reis and colleagues argue that aggregate ecosystem resilience can hide lasting structural changes. They interpret the quicker buyer recovery and slower seller recovery as evidence that demand supports continuity more than suppliers' immediate response. Their historical inference is qualified by heuristic role classification; no confidence level for future takedowns is stated. ^v1

## Summary

The paper introduces inferred buyer and seller roles into longitudinal Bitcoin networks, rather than treating all market counterparties as interchangeable users. That allows it to separate participants trading within one market, direct user-to-user trade, and participants using several markets at the same time. It finds highly unequal seller activity and different responses to market failures among the resulting groups.

Bayonet is particularly revealing. Aggregate activity may rebound while the network formed by suppliers working across multiple markets remains fragmented. Multisellers decline sharply into early 2018, and the market-to-market links they create largely disappear. That structure does not return within the dataset ending in February 2021. Buyers react differently: their shared-market network recovers by 2019. Direct seller-to-seller trade also returns during 2019–2020, while the median incomes of most seller types recover and the median income of sellers trading only user-to-user rises, which the authors read as a shift towards the user-to-user network.

These outcomes qualify the earlier ElBahrawy result. There is no contradiction in a turnover trend reversing within days while particular kinds of suppliers, cross-market links or trust relationships take much longer to recover. A service can also stay closed while other market structures recover. The relevant denominator and endpoint must travel with each timing claim.

This is evidence against both extremes: that removing a site eliminates its ecosystem, and that quick aggregate recovery makes intervention inconsequential. Some measured supplier structures are affected for years. The study nevertheless cannot distinguish genuine retirement from switching keys, currencies or unobserved services, nor prove how much physical drug distribution ceased. It is an observational record of several simultaneous closures and other changes, without an untreated equivalent ecosystem. Its entities and seller roles are algorithmic classifications rather than identities verified in court. Transferring its persistence times to rogue AI populations would require an argument about which analogous relationships are essential for useful independent operation.

## Key numbers

- About 40 million transactions; 31 markets; June 2011–February 2021 (Abstract, p. 1; Methods, p. 9; ^f1).
- 99% multiseller decline by Q1 2018 (Multihomers and categories, p. 5; ^f2); only two multisellers left by the end of Q2 2018 (p. 6; ^f3).
- Multibuyer recovery by 2019; seller-to-seller recovery in 2019–2020 (Multibuyer network, p. 7; Seller-to-seller network, pp. 8–9; ^f4).

## Methods and limits

- Proprietary clustering can merge or miss economic actors; behavioral role thresholds have no ground-truth fit. Low-volume sellers can be classified as buyers.
- Bitcoin coverage excludes privacy currencies and off-platform payments. Disappearance from this network is not necessarily cessation of business.
- Multihoming is activity on several observed markets, not migration to a new identity. Aggregate volume recovery and restored supplier connectivity answer different questions.

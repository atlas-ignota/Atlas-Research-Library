---
type: source
kind: paper
title: "Does it matter who pays for bond ratings? Historical evidence"
author: ["Jiang, John (Xuefeng)", "Harris Stanford, Mary", "Xie, Yuan"]
issued: 2012-09
publisher: "Journal of Financial Economics"
link: "https://doi.org/10.1016/j.jfineco.2012.04.001"
doi: "10.1016/j.jfineco.2012.04.001"
accessed: 2026-10-15
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
tier: 2
areas: ["AI security and control"]
topics: ["AI auditor incentives and market levers"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Does it matter who pays for bond ratings - Historical evidence

**Provenance.** DOI metadata verified with `bib`. Read author-posted article-in-press PDF from [John Jiang's research page](https://sites.google.com/view/johnjiang/research), including Tables 3–4 and robustness discussion; [direct author-linked file](https://drive.google.com/uc?export=download&id=1vhDahenE1OWQ53vi72xn5mEogaUolwer). The helper's SSRN open route was blocked. Article-in-press and final journal publication are versions of this work; page references use the downloaded 14-page edition.

**Who is behind it.** Accounting academics at Michigan State, Texas Christian University and Fordham, as stated in the byline. The paper studies an historical payment change; no funder or rating-agency employment is disclosed in the byline/acknowledgments read. The PDF bears Elsevier copyright; no open redistribution license was verified. The bibliographic TDM-license URL is not a CC license.

## Facts

- The comparison covers "797 bonds" issued 1971–1978, rated by both agencies (Tables 3–4, pp.10–11). It examines S&P's July 1974 switch from investor to issuer payment, with already issuer-paid Moody's as same-bond benchmark. Historical original dataset analysis. ^f1
- With controls, the estimated S&P-minus-Moody's change is 0.20 rating grades, reported p=.08 (Table 3, column 2, p.10). The authors summarize that S&P's ratings "increase relative to Moody’s" (p.10). Original difference-in-differences estimate; the table uses one-tailed tests for its specified directional hypotheses. ^f2
- Greater-conflict groups had larger increases: approximately 0.19 grades more for high expected fees and 0.22 for low-credit-quality groups (Table 4 discussion, p.10: "19% (22%) of a rating grade"). Original subgroup estimates, not effects on all issuer-paid bonds. ^f3
- A competing information mechanism is present: the authors report ratings became "more informative and less dispersed" after issuer payment, possibly due to increased information (p.12, §5). Original robustness findings; higher ratings alone do not establish lower predictive quality. ^f4

## Views

- Jiang, Harris Stanford and Xie interpret the selective increases as consistent with issuers gaining bargaining power through payment (p.13, §6). They argue that a pure information-sharing account does not explain why changes concentrate in high-conflict groups (§5). This is their interpretation of a natural comparison, not a randomized payment experiment. ^v1

## Summary

The study exploits a revenue-model change within one major rating agency rather than simply comparing agencies with different reputations and business models. Moody's same-bond rating supplies a benchmark for changes affecting credit quality or both agencies. Relative S&P ratings rose after it began charging issuers, particularly for bonds with more expected fee revenue or stronger incentives for favourable ratings.

This supports a specific concern for AI evaluator markets: a commercial customer's importance can change the evaluator's judgment even without an explicit contingent fee. But relative leniency is not equivalent to proven false certification. The paper does not test actual default prediction, and its own results suggest better information transmission on some measures after payment changed. S&P also introduced plus/minus distinctions during the period; the authors test alternative codings and acknowledge this complication. The historical market and corporate-bond outcomes should not be treated as a quantitative estimate of AI evaluator bias.

## Key numbers

- 797 bonds, 1971–1978 (Table 3; ^f1).
- Relative increase 0.20 grades, reported directional p=.08 (Table 3, col.2; ^f2).
- High-fee/low-credit subgroup incremental changes 0.19/0.22 grades (Table 4; ^f3).

## Methods and limits

Historical difference-in-differences with same-bond comparison and controls; identification still relies on assumptions about concurrent changes. Plus/minus rating refinements and altered information access complicate interpretation (§5, p.12). Statistical significance is sensitive to specification; quoted p-values retain the paper's directional testing convention. No randomized assignment, direct AI test or default-outcome validation.

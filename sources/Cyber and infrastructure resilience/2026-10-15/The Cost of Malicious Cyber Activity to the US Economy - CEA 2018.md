---
type: source
kind: report
title: "The Cost of Malicious Cyber Activity to the U.S. Economy"
author: ["Council of Economic Advisers"]
issued: 2018-02
publisher: "Executive Office of the President"
link: "https://trumpwhitehouse.archives.gov/wp-content/uploads/2018/02/The-Cost-of-Malicious-Cyber-Activity-to-the-U.S.-Economy.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Cost of Malicious Cyber Activity to the U.S. Economy

## Provenance
Original February 2018 CEA report. Read executive summary, externalities section 2 and computational appendix; infrastructure discussion checked. Found from the assigned starting point.

## Who is behind it
White House Council of Economic Advisers. Government economic analysis drawing heavily on public-company event studies, commercial surveys and prior literature; policy interest in cybersecurity incentives. The headline is the CEA's estimate, not an audited national loss total.

## Facts
- The report estimates "$57 billion and $109 billion in 2016" (executive summary, p. 1). Appendix pp. 59–60 gives $57.1–108.6bn, or 0.31–0.58% of GDP. As of February 2018; original CEA calculation. ^f1
- The lower scenario combines an annual breach probability of "13.85%", a market-value loss of 1.01%, and public-company equity value of $26.6tn, producing $37.2bn direct public-company losses (appendix p. 59). The equity input is Q4 2017 despite the headline's 2016 label. As of February 2018; CEA calculation using Ponemon and market data. ^f2
- It adds public-company spillovers of "$9.2 billion" using 0.8 linked firms times 0.32 return-shock transmission times $37.2bn (appendix p. 59, note 20). The multipliers come from general linkage studies by [Scherbina and Schlusche](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2363436), not a fitted cyber-specific multiplier. As of February 2018; CEA extrapolation repeating those inputs, original studies not re-read here. ^f3
- Without spillovers national estimates are $46.0bn and $87.3bn (appendix notes 21/26). The upper scenario infers about "3%" public reporting from one of 34 firms in a Google-related episode, scales 34 Reuters incidents to 1,156 and uses 26.78% event probability (pp. 59–60). As of February 2018; CEA scenario calculation. ^f4

## Views
- CEA calls costs borne outside the compromised firm "negative externalities" (section 2, p. 21), and argues infrastructure owners may rationally underinvest when economy-wide consequences are omitted (2D, p. 25). This is an incentive argument, not an estimated spending gap. ^v1

## Summary
The CEA combines an event-study estimate of public-company market losses with breach probabilities, assumed spillovers and extrapolation to private firms, government and individuals. Its scenarios place annual malicious-cyber losses at tens of billions of dollars.

The appendix is essential to interpreting the range. The lower scenario uses a commercial survey's two-year material-breach probability divided by two; the upper substitutes an underreporting-adjusted event probability inferred from a single episode. Spillovers use ordinary cross-firm financial-transmission estimates. Neither scenario directly measures all social welfare costs, and market-capitalization losses are not identical to resource losses.

The report gives the library an explicit economic rationale for infrastructure externalities and a historical loss scale. It does not quantify actual versus socially optimal infrastructure defence investment.

## Key numbers
- $57.1–108.6bn / 0.31–0.58% GDP (pp. 59–60).
- $46.0–87.3bn excluding assumed spillovers (notes 21/26).
- $9.2bn public-company spillover addition; 0.8 × 0.32 linkage multipliers (note 20).
- 13.85% versus 26.78% event probabilities (appendix).

## Methods and limits
Survey/event-study extrapolation with uncertain underreporting, selected public events and mixed data vintages. Range is a scenario range, not a confidence interval. Broader spillovers or uncompensated costs cannot be read as the amount by which infrastructure operators underspend.

---
type: source
kind: report
title: "Countering AI Chip Smuggling Has Become a National Security Priority: An Updated Playbook for Preventing AI Chip Smuggling to the PRC"
author: ["Grunewald, Erich", "Fist, Tim"]
issued: 2025-06-11
publisher: "Center for a New American Security"
link: "https://www.cnas.org/publications/reports/countering-ai-chip-smuggling-has-become-a-national-security-priority"
accessed: 2026-10-12
tier: 2
areas: ["AI policy and governance", "AI infrastructure security"]
topics: ["BIS export-control capacity and licensing","AI chip diversion and export verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Countering AI Chip Smuggling Has Become a National Security Priority: An Updated Playbook for Preventing AI Chip Smuggling to the PRC

**Provenance.** A CNAS working paper (web page dated 11 June 2025; the PDF is headed "JUNE 2025" and "A CNAS Working Paper"). PDF: https://s3.us-east-1.amazonaws.com/files.cnas.org/documents/Countering-AI-Chip-Smuggling-Has-Become-a-National-Security-Priority-CNAS-Working-Paper-2020-format_061125_Final.pdf. Found by the dot; checked by claude-1's importer on 2026-10-12. The importer read the web summary with its endnotes 1–14 and the whole PDF main text (printed pp. 1–31), plus the start of Appendix B. The PDF endnotes (15 onward), the figures (images) and the Colab model were not read. The web summary words one sentence differently from the PDF: the web says smuggled chips "would" make up 1–30% of inference compute "If the true number is close to the median"; the PDF says "could", "If the true number is within this distribution". No copyright or redistribution notice was found in the PDF text.

**Who is behind it.**
- Erich Grunewald is "a researcher on the compute policy team at the Institute for AI Policy and Strategy (IAPS)" (p. 2).
- Tim Fist is a CNAS adjunct senior fellow and "the director of emerging technology policy at the Institute for Progress" (p. 2). Fist worked five years on AI chips and software.
- Funding: "This project is made possible with the generous support of Open Philanthropy" (p. 2). CNAS says it takes no institutional positions.
- Stance: advocacy for tighter enforcement and more BIS funding. It backs specific bills: the April 2025 Senate whistleblower bill and the May 2025 location-verification bill. IAPS and IFP are organisations for this library. Both authors also helped later estimates (see Methods and limits), so those estimates are not independent of this one.

## Facts

- Headline estimate: "the authors estimate the total scale of AI chip smuggling to the PRC in 2024 could have ranged anywhere from 10,000 to several hundred thousand chips, with a median estimate of around 140,000" (Executive Summary, p. 5). The unit is chips, not H100-equivalents. The authors add: "It should be understood as a high-level distribution of possible outcomes, rather than a summation of confirmed smuggling cases" (p. 5). Original estimate, as of June 2025. ^f1
- Marketplace search: on three Chinese platforms the authors "found 132 domestic listings for export-controlled chips" (p. 5): 57 server listings and 75 card listings (p. 12). The implied stock is "around 100,000 H100 GPUs, as of December 2024", but "this data is patchy and likely unreliable" (p. 5), and "it is likely that at least some of these listings are fake or are for counterfeit goods" (p. 13). Original data collection. ^f2
- Model basis (Appendix A): "these estimates rest on a series of assumptions based on a small set of public data" (p. 30). The inputs are:
  - Pathway one: vendors "with a 90 percent confidence interval spanning from 38 to 150" (p. 30), and monthly volume per vendor "ranging from the bottom end of reporting (17 per month) up to the size implied by more regular, larger orders (1,000 per month)" (p. 31).
  - Pathway two: 1–10 cloud-provider fronts, each ordering 10,000–100,000 GPUs a year, with "a fraction of chips diverted ranging from 40 percent to 99 percent" (p. 31).
  - Mixture: "the authors assign a 95 percent chance to pathway one being pursued in 2024" (p. 31). ^f3
- Share of China's compute: smuggled chips could be "between 1 and 30 percent of its inference compute capacity (median 6 percent) or between 1 and 40 percent of its training compute capacity (median 10 percent)" of 2024 acquisitions (p. 5; repeated p. 13). ^f4
- BIS capacity: "The BIS has just six export control officers across all of East, South, and Southeast Asia" and "reportedly only two in-house Mandarin speakers as of May 2024" (p. 8). Enforcement spending: "the BIS’s budget for export enforcement is relatively small ($55 million in 2024)" (p. 15). This repeats BIS's FY2025 budget submission (web endnote 12), not read here. ^f5
- Proposal, not law: BIS should add "a notification requirement to the Export Administration Regulations (EAR) for location or ownership changes involving a foreign location or entity of more than 100 items controlled by ECCN 4A090" (p. 23). Draft text for a new § 743.7 is in Appendix B (p. 32). ^f6

## Views

- **Grunewald and Fist: smuggling undermines the controls.** AI "chip smuggling has likely been occurring at a scale that significantly undermines U.S. attempts to restrict the People’s Republic of China’s (PRC’s) access to advanced AI" (p. 5). On confidence they say: "The authors estimate that it is more likely than not that over 100,000 banned AI chips, worth several billion dollars, were likely smuggled into the PRC in 2024" (p. 13). They reason from four lines of evidence: precedent, incentives, six outlets' investigative reporting, and online listings. ^v1
- **The authors: DeepSeek is not proof that controls failed.** Of that reading they write "This is wrong for two reasons" (p. 16). The controls had not been in force long enough, and DeepSeek would have done better with better chips. ^v2
- **The authors: six recommendations** (pp. 6–7, 19–29). They are stronger industry due diligence, the notification requirement, software-based location verification, intelligence-community support for BIS, a whistleblower programme with qui tam suits, and the $313 million FY2026 BIS budget request. They argue the funding "would likely pay for itself through increased collection of fines on violators of the export rules" (p. 7). Industry's existing "compliance-plus" steps are "helpful but unlikely to dramatically reduce smuggling, given that most smuggling likely occurs further down the supply chain once chips have been sold by distributors" (p. 21). ^v3

## Summary

The paper argues that AI chip smuggling to China in 2024 was large enough to undercut US export controls. It builds a Monte Carlo estimate with a median of about 140,000 chips in 2024 and a range from about 10,000 to several hundred thousand. The model has two pathways. In the first, gray-market vendors resell small volumes bought through shell companies in third countries. In the second, front companies posing as cloud providers order large volumes and divert part of them. The inputs come from investigative journalism (WSJ, NYT, The Information, FT) and from the authors' own search of Chinese marketplaces.

It then explains the smuggling. Exporters face weak legal incentives to know their end users. BIS has few overseas officers and an enforcement budget the authors put at $55 million in 2024. Nvidia, with 80–95% of the market, sells through layers of server makers and distributors.

The second half is a playbook. Due diligence led by Nvidia and its partners. A BIS notification requirement for transfers of more than 100 controlled chips. Ping-based location verification. An intelligence-community analysis cell. Whistleblower awards and qui tam suits modelled on the SEC and the False Claims Act. A 64% BIS budget increase.

Enforcement question, this is the base estimate that later work extends. Epoch's 2026 resale model and ChinaTalk's 2025 figure both build on it.

## Key numbers

- 2024 smuggling: about 10,000 to several hundred thousand chips, median about 140,000 (p. 5; Appendix A, p. 30).
- 132 marketplace listings: 57 server and 75 card listings (pp. 5, 12).
- Smuggled share of 2024 PRC compute acquisitions: inference 1–30% (median 6%); training 1–40% (median 10%) (p. 5).
- BIS: six export control officers for East, South and Southeast Asia (p. 8); $55 million export enforcement budget in 2024 (p. 15); FY2026 request $313 million against $191 million current, a 64% increase (p. 7).
- Break-even claim: penalties on 2,100 H100s a year, "less than two percent of all estimated AI chips smuggled in 2024—it would pay for itself" (pp. 28–29).

## Methods and limits

- The estimate is a structured guess anchored on journalism and on listings that may be fake. It is not a sample. The authors say it focuses on how smuggling could succeed rather than fail (p. 31).
- The pathway probabilities (95% / 75% / 20% / 5%) are judgements, not data (p. 31).
- "Pays for itself" rests on penalties that could be imposed. Expected penalties are not collected revenue, and the paper gives no collection-rate evidence.
- Not independent of later estimates. Epoch's 2026 report says its resale side "draws on portions of a 2024 CNAS estimate" and thanks both authors ([[Diversion and resale - estimating compute smuggling to China]]). Grunewald co-wrote [[Export Auditors as Market-Powered Export Enforcement]], which cites this estimate. Agreement between these sources is therefore weaker corroboration than it looks.

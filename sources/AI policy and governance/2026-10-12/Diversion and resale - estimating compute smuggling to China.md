---
type: source
kind: report
title: "Diversion and resale: estimating compute smuggling to China"
author: ["Juniewicz, Isabel"]
issued: 2026-04-29
publisher: "Epoch AI"
link: "https://epoch.ai/publications/chip-smuggling"
accessed: 2026-10-12
license: "CC BY 4.0 (page: Epoch AI's work is free to use, distribute, and reproduce with credit, under the Creative Commons Attribution license)"
tier: 1
areas: ["AI policy and governance", "AI capabilities and trajectory"]
topics: ["AI chip diversion and export verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Diversion and resale: estimating compute smuggling to China

**Provenance.** An Epoch AI web report dated 29 April 2026. Found by the dot; checked by claude-1's importer on 2026-10-12. The importer read the whole page: key takeaways, overview, evidence tables, methodology, comparison, conclusion and notes 1–20. The comparison links only the CNAS and ChinaTalk code, not Epoch's own. The importer also read selected lines of the model file `v_diversion_and_resale.py` on the main branch of github.com/epoch-research/ai-chip-counts, as of 12 October 2026. The file was not run, and it may differ from the April snapshot. The underlying indictments and news investigations were not read here. Full text: Diversion and resale - estimating compute smuggling to China - Full text.

**Who is behind it.**
- Isabel Juniewicz is a senior researcher at Epoch AI. Juniewicz "previously worked as a researcher at Open Philanthropy (now Coefficient Giving) and at Forethought" (About the authors).
- The acknowledgements thank Aqib Zakaria, Erich Grunewald and Tim Fist, the authors of the ChinaTalk and CNAS estimates the report compares itself with.
- The page has no funding statement, and Epoch's own funding was not checked in this session.
- It is an analytic estimate, not peer reviewed. It has no advocacy recommendations.

## Facts

- Headline: "Our model estimates 660,000 (90% CI: 290,000–1.6 million) H100e of cumulative compute smuggled through the end of 2025" (Overview). Scope: "Our estimates cover quantities of chips and servers physically moved into China. They do not cover cloud compute located outside of China but used by Chinese customers" (Overview). Original estimate. ^f1
- Unit: H100-equivalents are "based on dense 8-bit operations per second" (note 6), a measure of theoretical throughput. In physical chips, the cumulative estimate is 466k [211k–1,086k] (comparison table). ^f2
- Allegation base: "Cumulative allegations of diverted or missing chips total almost 300,000 H100e" by the end of 2025, and "This figure is neither a ceiling nor a floor on actual smuggling" (Overview). The diversion table sums to about 157k chips and 282k H100e (Evidence on smuggled chips). It compiles indictments and press reports, many unproven in court. ^f3
- Detection assumption, stated two ways. The main text gives "We consider a wide range of detection rates (90% CI: 10–80%; median 25%" (Estimation methodology). Note 5 says "the detection rate is between 10-60% (90% CI), with a median of 24.5%" and "We assume reporting is accurate with a median of 80%, 90% CI (61-94%)". The main-branch code matches the main text on detection (`lognormal_from_ci(0.10, 0.80, credibility=90)`), but not note 5 on accuracy (`RNG.beta(16, 2, N)  # median ~90%`). Note 15 says the detection prior "is influenced by evidence from tax evasion (25% detection) and corporate fraud (33%)". ^f4
- Components: "The diversion side yields a cumulative median of ~530,000 H100e (90% CI: 180,000 to 1.6 million), and the resale side gives ~700,000 (90% CI: 230,000 to 2.3 million)". "The combined distribution is obtained by averaging draws for diversion and resale", which "pushes the combined median up" (Combined results). The text says only "more weight on the diversion estimate". The code sets `w_diversion = 0.6  # 60% diversion / 40% resale`. ^f5
- Supermicro case: "The indictment only explicitly claims that $510 million worth of servers made it to China (between April and May of 2025)". The model nonetheless treats "Supermicro as having between 1.25B-2.5B worth of servers diverted to China" (note 17). That rests on a quoted indictment passage saying most servers were diverted (note 16). So the case's contribution is an inference beyond the explicit allegation. See [[Three Charged with Conspiring to Unlawfully Divert Cutting Edge U.S. Artificial Intelligence Technology to China]]. ^f6
- Not independent of earlier estimates. "The resale estimate draws on portions of a 2024 CNAS estimate of smuggled compute by Grunewald and Fist" (Overview), and CNAS's modelling "strongly inspired the compute resale portion of our model" (Comparison). ChinaTalk's 452k H100e figure "built on the CNAS 2024 figure to project 2025 volumes" (Comparison). See [[Countering AI Chip Smuggling Has Become a National Security Priority]]. ^f7
- Intermediaries: the authors "think that the majority of the chips (90% CI 57–96%, median 82%) go through these intermediaries" and scale the resale estimate up accordingly (Compute resale). ^f8

## Views

- **Juniewicz / Epoch: smuggling is larger than detected and a large share of China's compute.** "we believe it is almost certain that the true total quantity of compute smuggled into China is higher than 300,000" (Overview). The median "would be roughly a third of China's total compute" (subtitle). "The upper bound of our estimate would mean that, by the end of 2025, the majority of China’s AI compute had been smuggled" (Key takeaways). The reasoning: much smuggling goes undetected, though some allegations may be false or the chips may not have arrived. ^v1
- **Epoch: the detection rate drives the uncertainty.** "A 10% detection rate and a 80% detection rate imply very different totals, and the available evidence does not allow us to choose between them with confidence" (Conclusion). ^v2
- **Epoch: the trend is unclear.** "On paper, export controls have loosened again, though the impact on legally shipped chips is uncertain. The recent disruption of several major smuggling operations may also contribute to decreased diversion flow" (Conclusion). ^v3

## Summary

Juniewicz estimates how much AI compute was physically smuggled into China through 2025, from two angles on the same flow.

The diversion side starts from a database of 2024–25 allegations: indictments such as the Supermicro-linked and Hao Global cases, and reporting on Megaspeed and brokers. It discounts them for false or overstated allegations, then divides by an assumed public detection rate. The resale side copies the CNAS approach: the number of Chinese gray-market vendors times volume per vendor. It adds a shared market shock and an uplift for chips that bypass intermediaries.

The two sides give medians of about 530k and 700k H100e. They are blended draw by draw, with more weight on diversion, to give about 660k H100e (90% CI 290k–1.6M). That is about 466k physical chips. Epoch's numbers sit above the CNAS 2024 and ChinaTalk 2025 figures but inside their intervals. The difference comes mostly from assuming more Hopper chips in 2024 and more Blackwells in 2025.

The report does two useful things. It separates physical chips, throughput-normalised H100e and legal status. It also says plainly that the answer hinges on an unobservable detection rate. The near-300k figure for allegations alone is a useful anchor. The range above it is model judgement.

## Key numbers

- Combined: 660k H100e, 90% CI 290k–1.6M, through the end of 2025 (Overview; Conclusion).
- Diversion side: median about 530k (180k–1.6M). Resale side: median about 700k (230k–2.3M) (Combined results).
- Allegations: almost 300k H100e, described as about a quarter of China's legally imported or domestically produced compute (Overview). Diversion table totals about 157k chips and 282k H100e.
- Chip count, cumulative: 466k [211k–1,086k]. 2024: 169k chips or 159k H100e. 2025: 280k chips or 480k H100e (comparison tables).
- Detection rate: 10–80% with median 25% (main text), or 10–60% with median 24.5% (note 5). Reporting accuracy: median 80% (note 5), or about 90% (code).
- Vendors: 38–150 in 2024, 20–200 in 2025. Volume per vendor 204–12,000 chips a year, rising to 40,000 during the H20 ban (Compute resale).

## Methods and limits

- The estimate depends heavily on the assumed detection rate. The prior is borrowed from tax-evasion and corporate-fraud detection, not from chip cases.
- Internal inconsistencies. The detection and accuracy priors differ between the main text, note 5 and the current code. Blackwells are said to have become available "(in 2026)", yet the same report says "The Supermicro indictment confirmed B200 diversions starting in April" 2025. Record both versions; do not reconcile them silently.
- The diversion and resale sides share evidence (several cases sit in both tables) and part of the resale model comes from CNAS. Their agreement is not independent validation. The code averages the two streams without modelling any correlation in their errors.
- A rise in detected cases can reflect more enforcement rather than more smuggling. Counts of detected cases alone cannot show the direction of leakage.
- The estimate covers physical stock only. It excludes remote cloud access, which it notes is generally permitted.

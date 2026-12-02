---
type: source
kind: paper
title: "The AI Risk Observatory: What Can We Learn from AI Disclosures in Annual Reports About Societal Resilience?"
author: ["Jaworski, Bart"]
issued: 2026-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.02281"
arxiv: "2610.02281"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI policy and governance", "Cyber and infrastructure resilience"]
topics: ["Corporate AI risk disclosure"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The AI Risk Observatory: What Can We Learn from AI Disclosures in Annual Reports About Societal Resilience?

**Provenance.** An arXiv preprint (v1, submitted 1 October 2026; the PDF footer instead says "Preprint. October 5, 2026"). Code is at github.com/84rt/AI-Risk-Observatory under Apache 2.0, with data under CC BY 4.0. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv PDF from the abstract through the code and data statement (pp. 1–9) and the appendix tables (Tables 5–6). The importer checked every quote and the licence on the arXiv abstract page. Appendices E–I (keywords, prompts, taxonomy definitions) and the repository were not read.

**Who is behind it.** Bart Jaworski, listed as "Independent Researcher". The acknowledgements thank "the UK AI Security Institute (AISI) Societal Resilience team for financial sponsorship and guidance on the direction of this research". The annual-report data came from FinancialReports.eu, a commercial provider. The work is government-sponsored and descriptive, framed around UK Critical National Infrastructure (CNI). It does not advocate a policy, though it discusses levers. The classifier is Gemini 3 Flash (Table 1).

## Facts

- Corpus: "9,821 annual reports from 1,362 UK listed companies" (Abstract). That is 9,482 reports for 2020–2025 plus 339 partial-2026 reports "collected as of April 2026" (§3.1; §5.3). Rates are per document, not per firm: "all “% of reports” rates below are document-weighted", and "the 2025 corpus comprises 1,561 documents from 884 companies" (§3.1, p. 2). Original. ^f1
- Coverage is uneven: the data provider gives "approximately 95% coverage for FTSE 350 companies but only around 28% for AIM". Gaps were filled from Companies House PDFs using OCR (§3.1, p. 3). ^f2
- Headline trend: "the share of reports mentioning AI risk rose from 2.8% (28 reports) in 2020 to 41.2% (643 reports) in 2025" (§4.1, p. 4). Adoption mentions rose from 13.8% to 45.2% (Abstract; Table 5). ^f3
- Depth: "In 2025, 643 reports mentioned the risk of AI, but only 67 of these reports (10.4%) were classified as substantive", that is 4.3% of all 2025 reports (§4.6, p. 7). Most risk disclosure is mid-level: "most risk disclosure (78.5%) is moderate, naming a risk area without mechanisms or mitigations" (§4.6). A report's band is "the substantiveness band held by the largest number of its passages (ties resolved to the higher band)" (§3.3, p. 4). So "substantive" means mostly substantive, not containing any substantive passage, which the Abstract's wording blurs. ^f4
- Validation: "474 human-annotated AI mentions drawn from 30 reports across 15 companies" (§3.4, p. 4). Risk-label precision is 0.82 and recall 0.97; adoption is 0.57 and 0.97 (Table 2). Mean Jaccard agreement on the ten-category risk taxonomy is 0.33 (§3.4). "Because no second independent annotator exists, no inter-annotator agreement baseline is available" (§3.4). The set is drawn "from large-cap Main Market filings published in 2023–2024 and does not independently validate performance on AIM filings or early-year reports" (§5.3, p. 9). ^f5
- Harms: "harm-tagged passages appear in only seven of 9,821 reports (nine passages in total, across 2020–2026)". On manual review, "five, across four reports, describe realized AI-caused incidents" (§4.4, p. 6). The Abstract's "seven reports" is the classifier count, not the confirmed count. ^f6
- Market segments: "In 2025, 57.8% of Main Market reports mentioned AI risk, compared with 6.4% of AIM reports" (§4.5, p. 7). This uses 703 Main Market and 171 AIM reports. 687 reports without a segment or on Aquis were excluded (§4.5, p. 6). ^f7
- CNI sectors: for Data Infrastructure, "90.0% of its 2025 reports (18 of 20) contain no AI risk mention", and Energy is "close behind at 80.0% (112 of 140)" (§4.5, p. 6). ^f8
- Vendors: "Microsoft is the most frequently named vendor by a wide margin (98 reports in 2025)", followed by Google (47), Amazon (42) and OpenAI (38). Vendor disclosures look most substantive, but "this partly reflects the rubric", because naming a provider meets the "named systems" criterion (§4.3, p. 5). ^f9

## Views

- **Jaworski: the method works for trends.** "we demonstrate that LLM-based extraction from annual reports is feasible and reproducible", producing "trend signals consistent with widely reported developments in AI adoption" (§1). Jaworski calls the method "sufficient to support the trend-level analysis" but says finer labels "carry more noise" (§3.4). ^v1
- **Jaworski: disclosure is not governance quality.** "A company with rich AI risk disclosure is not necessarily better governed than one that says nothing" (§5.3). The near-absence of harm disclosures "almost certainly reflects where incidents are reported rather than how often they occur" (§5.1). Annual reports are "a surface for tracking how companies frame AI risk, not for detecting realized incidents" (§6). ^v2
- **Jaworski: four explanations for the breadth-depth gap, unresolved.** These are the medium's own limits, immature governance, compliance-driven signalling, and strategic vagueness to limit liability (§5.2). The closest UK lever is Provision 29 of the 2024 UK Corporate Governance Code, which applies from financial years beginning 1 January 2026, "although it does not directly regulate the specificity of risk disclosure and does not apply to AIM" (§5.2). ^v3
- **Jaworski: the AIM gap "likely reflects AIM’s lighter governance regime"**, alongside differences in company size and resources (§4.5). This is an interpretation, not a causal estimate. ^v4

## Summary

The paper asks whether UK annual reports, read at scale by an LLM, can serve as a societal-resilience signal about corporate AI exposure. It uses nearly every UK-incorporated company listed on the Main Market, AIM or Aquis, and maps companies to CNI sectors. A keyword gate extracts 24,189 AI passages. A two-stage Gemini 3 Flash classifier then labels adoption, risk, vendor and harm mentions, assigns ten risk categories, and rates each passage boilerplate, moderate or substantive.

The trends are clear. AI-risk mentions went from 2.8% to 41.2% of reports between 2020 and 2025, with a step change in 2024. Cybersecurity became the second most-cited risk category, and information integrity and workforce risks grew from near zero. Named vendors cluster around Microsoft. Only 4.3% of 2025 reports carry mostly substantive AI-risk disclosure, and that share of risk-mentioning reports has held near 10% since 2023. Main Market reports mention AI risk about nine times as often as AIM reports. Data Infrastructure reports adoption at a mid-table rate yet rarely names AI risk. Confirmed AI-caused incidents appear in four reports out of 9,821.

The author is careful: disclosure is statements, not exposure or control quality, and annual reports are a poor incident source. The value is a reproducible, open, UK-wide baseline of how firms in CNI sectors talk about AI risk, sponsored by AISI's societal-resilience team. It pairs with [[Are Companies Taking AI Risks Seriously - A Systematic Analysis of Companies' AI Risk Disclosures in SEC 10-K forms]], a US study that the author says is consistent in direction. Its limits matter for any finer use. Validation covers only large-cap 2023–2024 filings, uses a single annotator and has weak risk-category agreement. Provider coverage of AIM is low, and the keyword gate misses oblique AI language.

## Key numbers

- 1,469 companies in universe; 1,362 with at least one report; 9,821 reports; 24,189 AI passages (Table 1; §3.1–3.2).
- AI-risk mention share: 2.8% (2020), 9.8% (2023), 30.4% (2024), 41.2% (2025) (Table 4).
- Substantive AI-risk share of all reports: 0.3% (2020), 4.3% (2025) (Table 4).
- 2025: Main Market 57.8% versus AIM 6.4% AI-risk mention; FTSE 100 68.6% (§4.5; Table 3).
- Harm: 9 tagged passages in 7 reports; 5 passages in 4 reports confirmed (§4.4).
- Validation: 474 passages, 30 reports, 15 companies; risk P/R 0.82/0.97; risk-taxonomy Jaccard 0.33 (§3.4; Table 2).

## Methods and limits

- Unit is a filed document, so duplicate formats and dual listings count twice. The 2025 figures cover 884 companies, not all 1,362 (f1).
- Provider coverage of AIM is about 28%, against 95% for the FTSE 350. Any AIM comparison rests on a partial, OCR-assisted sample that the validation set does not cover.
- A single annotator, adjudicated against the classifier's own disagreements. There is no inter-rater baseline, and adjudication toward the model can inflate measured agreement.
- Report-level substantiveness uses the modal band. A report with one substantive passage among many moderate ones counts as not substantive.
- Vendor counts measure naming, not purchasing. The rubric rewards naming.
- The conservative keyword gate misses oblique AI language, and false positives remain; the net error direction is not quantified (§5.3).
- Descriptive only. The sector and segment gaps are not causal estimates of governance regimes.

---
type: source
kind: report
title: "Evaluating LLM Capabilities for Commodity Classification"
author: ["Roberts, Maxwell"]
issued: 2026-08-05
publisher: "Institute for AI Policy and Strategy"
link: "https://www.iaps.ai/research/evaluating-llm-capabilities-for-commodity-classification"
accessed: 2026-10-12
tier: 3
areas: ["AI policy and governance"]
topics: ["BIS export-control capacity and licensing"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluating LLM Capabilities for Commodity Classification

**Provenance.** An IAPS issue brief. The page's metadata gives 5 August 2026; the page shows "Aug 5", and the PDF file name says August 2026. Found by the dot; checked by claude-1's importer on 2026-10-12.
- The importer read the web page and the full PDF, including the appendix table of eight test items: https://www.iaps.ai/s/Evaluating-LLM-Capabilities-for-Commodity-Classification-IAPS-August-2026-57pk.pdf.
- The dot could not open the PDF and treated the appendix as unavailable. It is readable, and it shows one error (f2).
- The model's full responses are not published.

**Who is behind it.** Maxwell Roberts of IAPS (compute governance programme). The brief has no funding or competing-interest statement. IAPS is an organisation for this library. The brief argues for government AI adoption. It tested an Anthropic model (Claude Opus 4.8) and suggests ChatGPT Enterprise for a pilot. No vendor ties are stated.

## Facts

- Method: "IAPS used qualitative methods to evaluate LLM performance". It "provided some example questions to the Claude Opus 4.8 model". "The model was provided with no scaffolding other than an “ecfr” tool" for the Code of Federal Regulations API (Evaluating LLM Performance at Commodity Classification). This is a demonstration, not a benchmark. ^f1
- Results (Appendix table): eight short item descriptions or images. The model's classification matches the listed correct answer for seven. For "A television camera that can operate in environments of up to 20 Roentgens per hour", the correct classification is listed as 6A999 and the model answered EAR99. The narrative text does not mention this miss. The extracted text of the image row (Vera Rubin board, 4A090.a) is garbled, so the count of seven relies on the narrative's statement that the model identified that board correctly. ^f2
- Weakness observed: "The model sometimes leaned on hints provided in the question", matching item parameters to the thresholds of a specific ECCN (Patterns in model behavior). ^f3

## Views

- **Roberts: the bar is zero errors, so the model must match a human.** "The acceptable level of errors in commodity classification is zero". "Because verifying a commodity classification requires the same amount of effort as performing it, human review of AI outputs does not save labor compared to humans directly performing the task" (Evaluating LLM Performance). This is asserted, with no timing comparison. ^v1
- **Roberts: the test was not enough.** "asking one-off questions of a commercial model with minimal scaffolding is insufficient". A real benchmark should use realistic inputs such as datasheets and end-use letters, ambiguous edge cases, and models from several providers (Directions for future research). ^v2
- **Roberts / IAPS: run a BIS pilot.** "BIS should establish a pilot program to test LLMs for commodity classification" (Executive Summary). It would use the pilot exemption in OMB M-25-21 §4(a)(i). "ChatGPT Enterprise is available at FedRAMP Moderate and would be suitable for this purpose, although BIS should also explore alternative vendors" (Recommendations). The aim is faster licensing, since BIS is "applying increased scrutiny to licenses" according to Under Secretary Kessler's 14 July 2026 testimony, which the brief cites. ^v3

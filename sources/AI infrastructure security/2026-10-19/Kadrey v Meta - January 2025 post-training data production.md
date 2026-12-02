---
type: "source"
kind: "judgment"
title: "Kadrey v. Meta Platforms, Inc. — Public Version of Discovery Order at ECF No. 374"
author: ["Hixson, Thomas S.","United States District Court, Northern District of California"]
issued: "2025-01-08"
publisher: "United States District Court, Northern District of California"
link: "https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-03417/pdf/USCOURTS-cand-3_23-cv-03417-30.pdf"
report-number: "3:23-cv-03417-VC, ECF 374; public version ECF 399 filed 2025-01-17"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Confidential inspection of AI training data and code in litigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Kadrey v. Meta Platforms, Inc. — Public Version of Discovery Order at ECF No. 374

**Provenance.** Five-page public version from GovInfo; signed January 8, filed publicly January 17, 2025. Located through the later legal commentary’s citation and read directly.

**Who is behind it.** Hixson rules on the authors’ RFP 118 and supplemental briefing. The order quotes Meta’s model papers and deposition evidence but does not independently verify the datasets’ contents.

## Facts

- The court orders production of datasets for the intellectual-property safety category, rather than every safety dataset: "The Court ORDERS Meta to produce the post-training datasets used to train and fine-tune the Llama models" (p.5, followed by the limitation to the Intellectual Property safety category). As of 2025-01-08. Original order. ^f1
- The separately identified SFT data is conditionally producible, and Meta must declare whether it was used for intellectual-property fine-tuning: "serve a declaration on Plaintiffs within seven days" (p.5). As of 2025-01-08. Original order. ^f2
- Raw/original inputs used to create post-training datasets are excluded on proportionality grounds: "the raw or original data from which the post-training datasets were created is not proportional to the needs of the case" (p.5). As of 2025-01-08. Original order. ^f3
- The order records prior production of pretraining datasets: "Meta has already produced" (p.3). As of 2025-01-08. Original order. ^f4

## Views

- Hixson treats post-training datasets as potentially additional infringing copies and says plaintiffs need not prove their merits claim before getting discovery (pp.2–3). He finds other safety categories unrelated to the request and the catchall anti-memorization demand vague (p.4). ^v1

## Summary

The order supplies the production-scope evidence that a protective order alone cannot provide. The authors sought four groups of post-training material plus the raw inputs from which those datasets were constructed. Hixson allows discovery of intellectual-property fine-tuning datasets and conditionally allows the SFT data identified in a deposition if it served that purpose. Meta must provide a declaration resolving that factual condition within seven days.

The court does not infer that a dataset definitely contains copyrighted books from ambiguous deposition testimony. Instead it finds a sufficient basis for discovery: a copy used for fine-tuning could be an additional allegedly infringing copy even if it is a subset of pretraining material already produced. The opinion therefore records both an existing pretraining production and a new post-training production obligation. It provides no inventory or date showing completion of that new production.

Limits are substantial. Other safety categories are outside RFP 118, the wider anti-memorization request is vague and could include personal-information concerns, and raw inputs are disproportionate relative to the case’s needs. No model parameter weights are ordered produced in this ruling. Inspection and confidentiality requirements must be obtained from [[Kadrey v Meta - protective order and 2026 amendment]], not inferred from the permission to obtain the datasets.

## Key numbers

- Seven-day declaration deadline concerning the identified SFT data (p.5).

## Methods and limits

Read all five pages. The signed decision date and public filing date differ. The quoted model-paper statistics on p.5 are not independently checked here or treated as court measurements.

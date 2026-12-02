---
type: "source"
kind: "webpage"
title: "Frontier Lab Hiring Documentation – Methodology"
author: ["Epoch AI"]
publisher: "Epoch AI"
link: "https://epoch.ai/data/frontier-lab-hiring-documentation/methodology"
accessed: 2026-10-14
tier: 2
areas: ["The field"]
topics: ["AI safety hiring, role fit and retention"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Frontier Lab Hiring Documentation – Methodology

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Downloaded methodology page: collection, taxonomy, reclassification and confidence; no code/archival audit; disclosure page not yet checked.

## Provenance
Epoch AI's methodology for its Frontier Lab Hiring dataset, read through the collection and classification sections.

## Who is behind it
Epoch produces the dataset and classifier. Its [transparency page](https://epoch.ai/about/transparency), checked during this import, lists donor support, work with OpenAI, Anthropic and other labs, and semiconductor/AI-stock investments. These relationships matter when interpreting its own labels. This is methodological self-description rather than independent validation; lab job boards supply the underlying ads.

## Facts
- Epoch scrapes Anthropic and OpenAI daily and publishes with a "seven-day delay" (Collection; as read October 14, 2026; original method). ^f1
- Classifier confidence expresses its own assessment "rather than a measured probability" of correctness (Confidence; original warning). ^f2

## Views
- Epoch treats job ads as signals of advertised priorities. Library inference: this is weaker evidence of realized staffing, budget allocation or headcount. ^v1

## Summary
The dataset records recruiting advertisements collected from two frontier-lab job boards. A posting has the lab's own identifier, and its open status means that it was returned in the day's scrape. Closing means it stopped being returned, so disappearance does not establish that a position was filled. Counts are published after a delay. A language model classifies the title, department and full advertisement using a documented taxonomy; the stated rules distinguish model safety from protection of the company's own information systems. The methodology also explains how revisions and taxonomy changes affect time series. Ordinary advertisement revisions receive new labels prospectively, whereas changes to the taxonomy, instructions or model can trigger reclassification of the full historical record. Apparent changes in old counts can therefore reflect measurement revisions. Model confidence labels express assessed ambiguity rather than empirical probabilities, and some near-identical descriptions receive different labels. A high-confidence share cannot substitute for a manual accuracy audit. Geographic counting also follows job-board location fields, rather than observed employee residence. The source provides a useful reproducible map of advertised recruiting priorities. A staffing forecast should preserve snapshots, taxonomy versions and units, then corroborate posting patterns with observed hiring or headcount before drawing conclusions about institutional capacity.

## Key numbers
- Seven-day publication delay (Collection; f1).

## Methods and limits
Scraped ads and model labels; taxonomy drift, classifier variation, multi-location counts and unknown recruiting outcomes. Code and independent validation unexamined.

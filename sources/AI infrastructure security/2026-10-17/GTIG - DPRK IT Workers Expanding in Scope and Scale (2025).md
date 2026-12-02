---
type: source
kind: post
title: "DPRK IT Workers Expanding in Scope and Scale"
author: ["Collier, Jamie"]
issued: 2025-04-01
publisher: "Google Threat Intelligence Group / Google Cloud"
link: "https://cloud.google.com/blog/topics/threat-intelligence/dprk-it-workers-expanding-scope-scale"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["DPRK remote-worker infiltration and hiring controls"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DPRK IT Workers Expanding in Scope and Scale

**Provenance.** Original GTIG follow-up to September 2024 Mandiant report; main text read in helper output. Not an independently released employer census.

**Who is behind it.** A security vendor reporting its own investigations and customer visibility, while selling detection and response services. The sample is not representative of all employers, and overlap with government cases and other vendors is unquantified. Collier writes for GTIG; the page does not detail study funding or a sampling protocol.

## Facts

- One worker used at least 12 personas in Europe and the U.S. in late 2024; personas are not employers. "at least 12 personas" (IT Worker Activity in Europe). As of 2025-04-01; original vendor investigation observation. ^f1

- Observed U.K. projects included web/bot/CMS, blockchain and an AI web application. "artificial intelligence (AI) web application" (IT Worker Activity in Europe). As of 2025-04-01; original vendor project observation; no employer count. ^f2

- A company laptop intended for New York was operating in London. "operational in London" (Facilitators Support European Operations). As of 2025-04-01; original vendor investigation observation. ^f3

- Former workers threatened to disclose or transfer proprietary project material after firing. "source code for internal projects" (Extortion Heating Up). As of 2025-04-01; original vendor incident description; no victim or payment count. ^f4

## Views

- GTIG assesses extortion attempts increased and targeted larger organizations since late October 2024. It hypothesizes a connection with enforcement pressure; no causal test is supplied. It also assesses corporate virtual/BYOD infrastructure reduces shipping-address and endpoint evidence (Virtual Workspace). ^v1

## Summary

This update broadens the earlier U.S.-focused mechanism account to Europe and virtual work environments. Its most specific headcount-like observation is actually a persona count: at least twelve identities controlled by one worker. The described U.K. project portfolio includes AI web development, but does not identify how many employers hired workers, let alone how many AI developers did.

Its new outcome evidence concerns extortion after workers were fired. The reported material included proprietary project data and source code, with threats to release it or provide it to competitors. The article asserts an increase in such attempts and larger targets from late October 2024; it does not give incident totals, payments or a consistent before/after series. The proposed link to law-enforcement pressure is explicitly interpretive. The virtual-workspace discussion also matters to detection evidence: access through personal devices and employer-hosted virtual systems may remove the laptop-shipping and endpoint trails used in earlier investigations. The source presents case observations and multi-source assessments, not a population study. It supplies no dated hiring-to-discovery pair or quantified effectiveness of the listed monitoring methods.

## Key numbers

- At least twelve personas controlled by one worker in late 2024 (Europe section); no company or placement denominator.

## Methods and limits

- No sample size, confirmed extortion-payment total, dated hire/discovery pairs or causal evidence linking disruption to extortion. AI project work is not evidence of frontier-model theft.

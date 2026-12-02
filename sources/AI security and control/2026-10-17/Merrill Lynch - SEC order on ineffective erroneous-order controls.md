---
type: "source"
kind: "report"
title: "In the Matter of Merrill Lynch, Pierce, Fenner & Smith Incorporated — Order Instituting Administrative and Cease-and-Desist Proceedings Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934 and Section 203(e) of the Investment Advisers Act of 1940, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2016-09-26"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2016/34-78929.pdf"
report-number: "34-78929; IA-4536; 3-17573"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Financial trading controls, override and independent verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of Merrill Lynch, Pierce, Fenner & Smith Incorporated — Order Instituting Administrative and Cease-and-Desist Proceedings Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934 and Section 203(e) of the Investment Advisers Act of 1940, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order

**Provenance.** Primary SEC order, found through the agency’s later Market Access Rule enforcement examples. Read the summary, control design, incident narratives and review failings; no values retained from flattened Exhibit A.

**Who is behind it.** Original SEC enforcement findings settled without admission or denial, apart from jurisdiction. The 15 narrated incidents are selected examples, not a measured sample of all errors or firms.

## Facts

- Hard blocks existed but "thresholds were set at such high levels" that they failed to prevent erroneous orders (§2, p.2). Original findings for July 2011–December 2014. ^f1
- Two erroneous orders drove stock prices down "approximately ninety-nine percent within two seconds" (§3, p.3). These are market-impact times after order execution, not regulator or firm response times. Original SEC findings. ^f2
- For institutional cash equities some share limits ranged from 5m to 25m (§13, p.5). Two strategies’ 25m limits were reduced to 50,000 "after the SEC staff’s investigation had begun" (footnote 5, p.5). Original control/calibration and remediation findings, June 2013. ^f3
- Required fixed-income controls were absent for "seven months after the Rule’s compliance date" (§5, p.3); annual CEO certifications for 2013 and 2014 also failed requirements. Original enforcement findings, distinct from the legal requirements themselves. ^f4

## Views

- SEC says earlier trading aberrations should have prompted timely evaluation and remediation (§4, p.3). It distinguishes existence of hard blocks from reasonable calibration and complete application across trading channels (§§9–16, pp.4–6). ^v1

## Summary

Merrill Lynch implemented quantity, notional-value, limit-price and duplicate-order checks in response to Rule 15c3-5. Hard blocks rejected orders above the configured thresholds, but their levels and channel coverage left ordinary erroneous orders able to pass. Controls sensitive to average daily volume or likely market impact existed in some legacy systems yet were not extended across all order flow.

The order narrates 15 incidents (§§17–31), showing repeated exposure rather than one isolated software accident. Its rapid price movements measure the damage window, not the speed of an eventual stop. It separately finds missing capital/credit controls for desks, delayed fixed-income coverage, inadequate effectiveness review and certification failures. Censure, cease-and-desist relief and a $12.5m penalty followed (Part IV). The source supports a distinction between technical control operation and suitability of its thresholds; it supplies no measured kill-switch performance.

## Key numbers

Two price falls of about 99% within two seconds (§3); 25m→50,000 share limit reduction (p.5 n.5); $12.5m penalty (Part IV).

## Methods and limits

Retained numbers come from narrative paragraphs and footnotes, not the flattened incident table. Selected settled enforcement evidence cannot establish population prevalence or measured stop latency.

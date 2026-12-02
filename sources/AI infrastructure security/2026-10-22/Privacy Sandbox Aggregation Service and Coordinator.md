---
type: source
kind: report
title: "Privacy Sandbox Aggregation Service and Coordinator"
author: ["Bakos Lang, Elena", "Pope, Giacomo", "De Ferrari, Giovanni", "Nguyen, Huy", "Yao, Lydia", "Pornin, Thomas", "Colgan, Tyler", "Gazdag, Viktor"]
issued: 2024-04-02
publisher: "NCC Group Security Services, Inc."
commissioned-by: "Google LLC"
edition: "Public report v2 (download filename); cover dated April 2, 2024"
pages: 88
link: "https://www.fox-it.com/media/m3yogjsq/_ncc_group_google_privacy_sandbox_public_report_v2.pdf"
landing-page: "https://www.nccgroup.com/research/public-report-google-privacy-sandbox-aggregation-service-and-coordinator/"
accessed: 2026-10-22
license: "Permission required for copying; no reuse licence found in the checked material"
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
full-text-reason: "Cover prohibits copying all or part without NCC Group permission; permission not established."
status: unreviewed
standing: noncanonical
---

# Privacy Sandbox Aggregation Service and Coordinator

**Provenance.** Imported from the dot escher 2026-10-22 draft. Checked the primary PDF obtained with fetch-source and the [publisher landing page](https://www.nccgroup.com/research/public-report-google-privacy-sandbox-aggregation-service-and-coordinator/). Bibliography follows the cover; no DOI or arXiv identifier found. The publisher's NCC-domain PDF route is another location of this work, not another edition independently compared.

**Who is behind it.** NCC Group assessed a Google-commissioned system (cover). This is a commercial assessor/client relationship. Individual biographies and other funding were not checked.

## Facts

- NCC could "retrieve role credentials" before remediation. After Terraform metadata changes, its 2023-03-31 retest found ssm-user and root "unable to retrieve metadata" through the illustrated tokenless request (finding NCC-E004186-7DQ, p. 46). Original test observations. ^f1
- Of nine findings, six have status "Fixed" and three "Risk Accepted" (p. 4, Table of Findings; rows visually checked). Original dispositions, as published 2024-04-02. ^f2
- The three accepted findings—S3 overwrites, Lambda code signing, and excessive IAM permission—each retain "Not Fixed" in their 2023-03-31 retest results (pp. 48, 57, 59). Original finding-level records. ^f3

## Views

- NCC's executive summary says the proposed fixes "effectively addressed all findings" (p. 2); it states no numerical confidence. The finding-level dispositions above qualify that broad assessment. ^v1

## Summary

The report distinguishes a reproduced metadata-access repair from accepted residual risks. Read closure at finding level: an accepted disposition does not establish a technical repair. The evidence concerns a tested deployment; extrapolating to complete credential isolation or current fleet-wide containment would require additional evidence. These extrapolation limits are the importer's assessment.

## Key numbers

- Disposition counts and denominator: [[#^f2]].

## Methods and limits

This import checked the cover, executive summary, findings table, dashboard, architecture methodology, and selected finding/remediation sections. Printed p. 4 and the retest on printed p. 46 were inspected as rendered PDF pages; physical and printed page numbers agree. The remaining report was not read in full. No test was independently reproduced, and source code, current configuration and deployed populations were not checked. The summary is deliberately short to respect reproduction limits.

## Full-text availability

The cover states that the document and templates "cannot be copied (in full or in part)" without NCC Group permission (p. 1). No full text made.

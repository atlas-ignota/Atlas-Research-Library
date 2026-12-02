---
type: "source"
kind: "post"
title: "An update on the April 2022 outage post-incident review"
author: ["Tria, Mike"]
issued: "2022-11-28"
publisher: "Atlassian"
link: "https://www.atlassian.com/blog/company-news/pir-update-november2022"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An update on the April 2022 outage post-incident review

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Atlassian November 2022 - Remediation and Recovery-Test Follow-Through.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Original HTML article.

**Who is behind it.** Atlassian operator update by Mike Tria; self-report with customer-trust interest. No independent verification or measured achieved RTO/RPO is disclosed.

## Facts

- Atlassian reported 90% of internal tooling improvements completed, a completed tabletop, and a still-scheduled IM simulation. Exact excerpt: "completed 90% of our internal tooling improvements" (3. Revise our incident management process for large incidents). As of 2022-11-28. Original operator remediation update. ^f1
- The technical multi-site/multi-product restoration exercise remained a next-quarter plan, whereas first SEV0 tabletop had happened. Exact excerpt: "Next quarter, the teams will run a technical" (2. Accelerate our Disaster Recovery (DR) program). As of 2022-11-28. Original operator status statement. ^f2
- Fourteen-day deletion suspension was still an upcoming new control. Exact excerpt: "Upcoming new control: Site Delayed Deletion" (1. Establish universal soft deletes across all systems). As of 2022-11-28. Original operator development status. ^f3

## Views

- Atlassian reports completed remediation work and exercises while separately scheduling technical restoration tests. The distinction prevents plans from becoming evidence of measured recovery. ^v1

## Summary

This later operator update follows Atlassian’s April 2022 outage. It advances the record beyond the original postmortem by reporting tooling and customer-support changes, but the status of different workstreams varies. Tabletop exercises had occurred while a hands-on multi-site restoration exercise remained a next-quarter plan. The deletion-suspension control was also described as upcoming. Consequently, neither the overall programme nor the future recovery test should be described as fully validated. The account is first-party and aimed partly at rebuilding customer trust. The import read the complete update, without reviewing exercise records, implementation changes, later reports or achieved recovery objectives. It establishes a dated remediation-status claim rather than independent end-to-end recovery assurance.

## Key numbers

- Atlassian reported 90% of internal tooling improvements completed, a completed tabletop, and a still-scheduled IM simulation. (see [[#^f1]]).
- The technical multi-site/multi-product restoration exercise remained a next-quarter plan, whereas first SEV0 tabletop had happened. (see [[#^f2]]).

## Methods and limits

Read complete original article text including all four investment sections and next steps; no linked previous updates, exercise records or independent tests.

## Source and versions

- https://www.atlassian.com/blog/company-news/pir-update-november2022

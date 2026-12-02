---
type: source
kind: report
title: "Anthropic PBC v. United States Department of War, Nos. 26-1049 and 26-1162"
author: ["Katsas, Gregory G.","Henderson, Karen LeCraft"]
issued: 2026-09-25
publisher: "U.S. Court of Appeals for the District of Columbia Circuit"
link: "https://www.govinfo.gov/content/pkg/USCOURTS-caDC-26-01049/pdf/USCOURTS-caDC-26-01049-0.pdf"
report-number: "Nos. 26-1049 and 26-1162; Document 2194984"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Anthropic PBC v. United States Department of War, Nos. 26-1049 and 26-1162

**Provenance.** Published federal appellate merits opinion and dissent, Document 2194984, 51 PDF pages. Read case identification, majority's deployment/testing analysis and dissent's statutory disagreement. Found while following the district-court record forward.

**Who is behind it.** Judge Gregory Katsas writes for a majority with Judge Neomi Rao; Judge Karen LeCraft Henderson dissents. Institutional legal adjudication, relying on an administrative record and declarations rather than an independently operated safety experiment.

## Facts

- The majority accepts that after delivery Anthropic cannot monitor or control deployed models (majority pp.20–23, technical-control discussion). Its concern instead includes restrictions embedded before delivery; the opening states Anthropic "encodes restrictions into Claude" (p.4). As of 2026-09-25; court account of the record, not proof of developer remote access. ^f1
- The court denies challenges to the Department's FASCSA exclusion: "We reject these challenges" (p.4). Same date; original disposition under a different statutory proceeding from the Northern District of California's §3252 case. ^f2

## Views

- The majority reasons that absence of a remote kill switch does not exhaust procurement risk: preexisting refusals, future versions and limits of predeployment testing can affect whether Claude functions as the Department intends (pp.20–23). This is a legal risk judgment, not a measured safety-classifier result. ^v1
- Henderson disputes the statutory interpretation permitting this treatment of disclosed usage constraints, describing the conduct as "honest and upfront enforcement of restrictions" in the dissent's closing discussion. The dissent is not the court's holding. ^v2

## Summary

This opinion is useful because it does not depend on a developer retaining remote runtime control. The majority accepts the postdelivery constraint described in Anthropic's evidence, yet distinguishes it from behavioral restrictions already encoded in a model and the uncertainty involved in new versions. It considers advance testing an imperfect answer to those concerns and sustains the Department's exclusion under the Federal Acquisition Supply Chain Security Act.

That creates an important evidentiary separation for the library: lack of developer visibility or a technical cutoff is a technical architecture question; whether that arrangement and its embedded refusals create a legally cognizable procurement risk is a different question. The majority's result should not be described as evidence that Anthropic can remotely disable Claude Gov, or as a public evaluation of the safety of disconnected deployments.

The decision also prevents the district court's August ruling from being presented as the whole legal story. These are distinct proceedings and statutory authorities; the D.C. Circuit opinion is not an appellate reversal of Judge Lin's California case. The dissent argues that the majority expands the supply-chain statute beyond the relevant kind of sabotage/manipulation, emphasizing the disclosed nature of the restrictions.

## Key numbers

- Two consolidated petitions: 26-1049 and 26-1162; decided September 25, 2026.
- No classifier precision, refusal-rate benchmark or shutdown latency established.

## Methods and limits

Judicial review of administrative action; no independent safety audit. Detailed contract addenda and classified deployment test records were not inspected in this run.

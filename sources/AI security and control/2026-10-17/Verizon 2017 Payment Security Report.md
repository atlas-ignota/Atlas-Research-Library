---
type: "source"
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Third-party evaluation and audit of frontier AI"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Verizon 2017 Payment Security Report"
author: ["van Oosten, Ciske","Hackett, Sky","Turner, Anne"]
issued: "2017-08-31"
publisher: "Verizon"
link: "https://www.verizon.com/business/resources/reports/2017-payment-security-report-en.pdf"
tier: 2
---

# Verizon 2017 Payment Security Report

**Provenance.** Read definitions, compliance-effectiveness discussion, Appendix A pp.50–52, methodology p.56 and publication details p.58 in the official PDF.

**Who is behind it.** Verizon’s QSA and forensic-investigation business; original casework with a commercial incentive to promote assessment and maintenance services.

## Facts

- Methodology separates QSA assessment data for 2015–2016 from forensic payment-card breach cases investigated in **2010–2016** (p.56). It calls the latter “separate from our PCI DSS assessment dataset”. Original design description, August 2017; no overall breach-case N supplied here. ^f1
- The breach population was “mostly non-PCI DSS attested” (p.51), so it is not a population of previously passed audits. Original casework qualification, same window as f1. ^f2
- The report says no Verizon PCI customer reported a payment-card compromise after assessment (p.50): “None of Verizon’s PCI customers”. It provides neither a customer/exposure denominator nor independent breach ascertainment for that statement. Original self-report, as of publication. ^f3

## Views

- Verizon interprets lower reconstructed compliance in breached companies as support for sustained controls; it does not estimate the probability of a breach after a clean assessment (pp.50–52). ^v1

## Summary

The report compares two separate populations. Its no-fully-compliant-at-breach claim concerns retrospective control status, not an assessor’s earlier opinion. The claimed observation period also varies: p.51 says twelve years, while p.56 dates the comparative dataset 2010–2016; do not silently equate them.

## Key numbers

2010–2016 forensic comparison; prior-assessment miss rate unavailable.

## Methods and limits

Convenience casework, differing QSA/PFI procedures, incomplete prior-attestation coverage and unknown Ns prevent a matched prior-clean-opinion rate.

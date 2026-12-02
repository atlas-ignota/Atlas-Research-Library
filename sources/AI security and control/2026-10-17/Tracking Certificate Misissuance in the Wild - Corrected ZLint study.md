---
type: "source"
kind: "paper"
title: "Tracking Certificate Misissuance in the Wild"
author: ["Kumar, Deepak","Wang, Zhengping","Hyder, Matthew","Dickinson, Joseph","Beck, Gabrielle","Adrian, David","Mason, Joshua","Durumeric, Zakir","Halderman, J. Alex","Bailey, Michael"]
issued: "2018-05"
publisher: "2018 IEEE Symposium on Security and Privacy (SP)"
link: "https://doi.org/10.1109/SP.2018.00015"
doi: "10.1109/SP.2018.00015"
accessed: "2026-10-17"
license: "Noncommercial reproduction permitted with notice and full citation (PDF p.1)"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Tracking Certificate Misissuance in the Wild

**Provenance.** Corrected final paper at [author host](https://zakird.com/papers/zlint.pdf), DOI verified with bib. Read the final body and scanned appendices; rendered p.4 to check Figure 2 rows. Read [official errata](https://www.ieee-security.org/TC/SP2018/errata/errata-22-3.pdf). An earlier anonymous “Jupiter” draft is another version of this work, not the final edition; its GlobalSign post-patch anecdote is not retained here.

**Who is behind it.** Researchers at Illinois, Michigan and Stanford, with NSF funding. They built and evaluate ZLint themselves; they also maintain certificate-measurement infrastructure. External CA feedback exposed errors in their checker. No independent audit of all lints is reported.

## Facts

- ZLint implements "220 lints" for certificate properties testable in isolation (p.1 Introduction; §III). It cannot establish domain-owner authorization or every operational control. Original tool/method, 2017 data reported in 2018. ^f1
- The default snapshot contains 61M current certificates and 170M historically trusted certificates, valid as of "July 23, 2017" (§IV p.3). Annual issuance cohorts are a different denominator. Original dataset. ^f2
- Figure 2 p.4 reports 2012: 287,454 error-bearing certificates/2.3M issued (12.4%); 2017: 23,207/102M (0.02%). Exact row labels: "Year", "Certificates", "w/ Errors". Original measurements; both rows visually confirmed from the PDF, and denominators rounded by the authors. ^f3
- Adoption: ZLint was integrated into the search engines "crt.sh" and "Censys" (§III p.3). The authors also report CA contributions and Censys maintenance commitment. Original contemporaneous deployment report, 2018. ^f4
- GoDaddy's earlier SAN defect was followed by an error rate of 0.1%: "Since the issue was resolved in 2013" (§VI p.8). The source reports 38K errors (2.4%), 95% from late2012/early2013. It does not show public disclosure caused the fix. Original retrospective measurement. ^f5
- The official errata attribute false high-error rankings to an ASN.1 parser defect and an ExplicitText check, affecting seven named organizations. Exact correction: "Both errors have been corrected" (errata p.1). Final paper footnote5 confirms use of corrections. This concerns checker errors, not CA remediation. ^f6

## Views

- The authors recommend lints as a way to focus further investigation rather than sufficient grounds for automatic distrust, and recommend continuing independent monitoring of operational properties beyond certificate structure (§VII pp.9–10). ^v1

## Summary

The paper operationalizes outside scrutiny by checking certificate artifacts against dated formal requirements, then connecting issuance patterns to broader management concerns. Its corrected results show a large aggregate decline in mechanical errors over issuance cohorts while retaining a long tail of small issuers with persistent defects. Browser actions correlate with higher error rates among larger organizations, but related subsidiaries reduce independence and the result is retrospective, not causal prediction.

The deployed checker and search-engine integration provide concrete evidence of an ecosystem practice change. The GoDaddy comparison supplies a narrower post-fix issuance observation without establishing what caused the repair. The errata are equally relevant: tools used to hold issuers accountable can themselves falsely flag organizations, and CA feedback helped correct the analysis. Certificate syntax checks also leave domain validation and many operational processes unobserved.

## Key numbers

- Figure 2 issue-cohort error rates: 12.4% in2012 versus0.02% in2017 (f3).
- July2017 current-valid snapshot and annual cohorts differ: Table I's roughly140K/61M (~0.2%) must not be substituted for the2017 issue-cohort result.
- 220 lints; deployed in crt.sh/Censys (f1/f4). No incident-discoverer breakdown or auditor miss rate.

## Methods and limits

NSS/Censys trusted-certificate dataset; requirement-effective-date filtering; CA organization/owner mappings and retrospective correlations. Corrected final edition used. Several minor internal inconsistencies remain (including caption-versus-prose multipliers); those figures are omitted. Mechanical nonconformance is not equivalent to fraudulent or unauthorized issuance.

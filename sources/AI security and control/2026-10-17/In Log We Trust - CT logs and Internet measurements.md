---
type: "source"
kind: "paper"
title: "In Log We Trust: Revealing Poor Security Practices with Certificate Transparency Logs and Internet Measurements"
author: ["Gasser, Oliver","Hof, Benjamin","Helm, Max","Korczynski, Maciej","Holz, Ralph","Carle, Georg"]
issued: "2018"
publisher: "Lecture Notes in Computer Science"
link: "https://doi.org/10.1007/978-3-319-76481-8_13"
doi: "10.1007/978-3-319-76481-8_13"
accessed: "2026-10-17"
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

# In Log We Trust: Revealing Poor Security Practices with Certificate Transparency Logs and Internet Measurements

**Provenance.** PAM2018 paper found by following the CA incident studies' citations. Bibliography verified using bib. Read [author-hosted published PDF](https://olivergasser.net/papers/gasser2018log.pdf), body pp.173–183; references skimmed. Rendered Table2 p.179 for row/column checking.

**Who is behind it.** Academics at TUM, Grenoble Alps/Delft and Sydney. German BMBF projects X-Check16KIS0530 and DecADe16KIS0538 funded the work; Farsight supplied DNSDB data. Google supplied information about CT-over-DNS deployment. No CA/vendor marketing role stated.

## Facts

- Researchers downloaded "600 M log entries" from30 CT logs, yielding216.8M unique certificates and7.8M chain certificates (§4 p.176). Collection through2017-10-09; original measurement. Entries, certificates and chains are separate units. ^f1
- They found "907 k" nonexpired certificates violating BRs (Introduction p.174; §5 p.178 reports1.3%). The relevant nonexpired CT population is70.2M in Table2 p.179, visually checked in the CT-logs/not-expired cell. Not907K out of600M entries. Original2017 measurement. ^f2
- Most violation-bearing objects were signed by "revoked" intermediate certificates (§5 p.179). This limits inference about currently browser-trusted harmful issuance from the907K figure. Original observation,2017. ^f3
- At most16.8K/109.2M queried domains (0.015%) appeared to support HTTP gossip endpoints after baseline filtering (§7 pp.182–183): "This is an upper bound". Possible false positives remain. Original2017 deployment measurement, not current2026 status. ^f4

## Views

- The authors argue CT makes issuance inspectable and lets researchers notify affected CAs. They warn that log publication alone does not establish deployment of consistency/gossip mechanisms (§§2/7/8). This is an empirical2017 limitation, not a claim that CT can never support them. ^v1

## Summary

This study uses public logs as a population of inspectable artifacts, applies certificate lints, compares them with active network scans, and examines mechanisms intended to detect dishonest log views. It supplies an empirical example of outside researchers checking what authorities issued without relying on annual audit samples. The study also demonstrates why an apparently large defect count needs careful conditioning: duplicate log entries are not distinct certificates, nonexpired objects need not have a currently trusted chain, and certificate construction is narrower than domain-validation correctness.

The gossip measurement adds a different assurance boundary. Even a large public-log corpus does not prove that users are checking inclusion or consistency sufficiently to detect every log equivocation. The authors' filtered endpoint count is explicitly an upper bound and belongs to2017. Their active-scan comparisons and passive vantage points also sample particular services, domains and traffic; they do not establish all Internet certificates or universal monitoring.

## Key numbers

- 600M entries/30 logs →216.8M distinct certificates;70.2M nonexpired (2017; f1–f2).
- 907K nonexpired BR violations (1.3%); most signed by revoked intermediates (f2–f3).
- Gossip upper bound0.015% of109.2M tested domains (f4).

## Methods and limits

CT download, cablint, active IPv4/IPv6 TLS scans, CRL retrieval and passive DNS. No auditor miss rate or incident self-disclosure breakdown; no controlled causal estimate of CT's effect. Logging, independent monitoring and consistency verification are distinct.

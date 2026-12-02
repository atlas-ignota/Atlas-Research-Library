---
type: "source"
kind: "paper"
title: "Herding Vulnerable Cats: A Statistical Approach to Disentangle Joint Responsibility for Web Security in Shared Hosting"
author: ["Tajalizadehkhoob, Samaneh","van Goethem, Tom","Korczyński, Maciej","Noroozian, Arman","Böhme, Rainer","Moore, Tyler","Joosen, Wouter","van Eeten, Michel"]
issued: "2017-08-22"
publisher: "arXiv"
link: "https://arxiv.org/abs/1708.06693"
doi: "10.1145/3133956.3133971"
arxiv: "1708.06693"
original: "https://arxiv.org/html/1708.06693"
accessed: "2026-10-20"
license: "arXiv.org perpetual non-exclusive license"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cybersecurity control effectiveness and insurance evidence"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Herding Vulnerable Cats: A Statistical Approach to Disentangle Joint Responsibility for Web Security in Shared Hosting

**Provenance.** Imported from dot escher's Herding Vulnerable Cats - Provider-Level Patching Associations.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: The fourfold association is checked in abstract prose, not inferred from a graph. Do not retain malware/phishing counts or coefficient values without further checks.

**Who is behind it.** Academic security-measurement authors study shared hosting using observational indicators and abuse records; funding and independent replication not checked.

## Facts

- The study constructs 15 security/patching indicators for 442684 domains across 1259 shared-hosting providers. Exact excerpt: "442,684 domains" (Abstract; Introduction contribution list). As of 2017 report; Original author report or experiment; not independently replicated. ^f1
- Its provider-level regression associates web-application-security factors with about fourfold fewer phishing incidents from bottom to top decile, controlling for size; this is not an assigned intervention. Exact excerpt: "4 times fewer phishing incidents" (Abstract; Sections 6–7). As of 2017 report; Original author report or experiment; not independently replicated. ^f2
- Authors explicitly warn that provider-level associations need not hold at domain level and must not be read as individual causal effects. Exact excerpt: "not to interpret aggregate-level analyses as individual causal relationships" (Section 5, ecological-fallacy discussion). As of 2017 report; Original author report or experiment; not independently replicated. ^f3

## Views

- Tajalizadehkhoob and colleagues: Latent factors can help disentangle provider and customer security contributions. Reasoning: Indicators alone can reverse under exposure/complexity controls; factor analysis aims to recover broader underlying effort. Confidence/limits: Not quantified. ^v1

## Summary

The paper measures security and software-patching indicators on 442684 domains at 1259 shared-hosting providers and links latent factors to provider-level phishing/malware records. It reports a large adjusted association for web-application security while demonstrating why isolated indicators are misleading. In particular, aggregate findings may not apply to the sites where compromise occurs, and unobserved software prevalence or complexity can confound patch-status effects. This is evidence about aggregate responsibility and associations, rather than a causal ranking of automatic updates or other controls. Author interpretation of latent security effort also depends on how software detection, version hiding and exposure are measured.

## Key numbers

- The study constructs 15 security/patching indicators for 442684 domains across 1259 shared-hosting providers. (Abstract; Introduction contribution list).

## Methods and limits

Selected abstract and contributions, Section 5 ecological-fallacy discussion and regression-method passages read; no raw data, plots, final ACM edition comparison or replication.

## Other versions and related editions

- https://doi.org/10.1145/3133956.3133971
- https://arxiv.org/abs/1708.06693v1

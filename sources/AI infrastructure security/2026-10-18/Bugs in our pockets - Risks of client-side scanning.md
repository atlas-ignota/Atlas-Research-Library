---
type: "source"
kind: "paper"
title: "Bugs in our pockets: the risks of client-side scanning"
author: ["Abelson, Harold","Anderson, Ross","Bellovin, Steven M","Benaloh, Josh","Blaze, Matt","Callas, Jon","Diffie, Whitfield","Landau, Susan","Neumann, Peter G","Rivest, Ronald L","Schiller, Jeffrey I","Schneier, Bruce","Teague, Vanessa","Troncoso, Carmela"]
issued: 2024-01-01
publisher: "Journal of Cybersecurity"
link: "https://doi.org/10.1093/cybsec/tyad020"
doi: "10.1093/cybsec/tyad020"
arxiv: "2110.07450"
accessed: 2026-10-18
license: "CC BY-NC 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Client-side content scanning and safeguards"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Bugs in our pockets: the risks of client-side scanning

**Provenance.** Read the published journal PDF, particularly its client-side scanning model, Apple case and conclusions (pp 14–16); delegated reader also compared its 2021 preprint. DOI verified with bib. arXiv 2110.07450 is the earlier version of the same work, not a separate source. The author-hosted published PDF is https://people.csail.mit.edu/rivest/pubs/AABBx24.pdf. Bugs in our pockets - Risks of client-side scanning - Full text.

**Who is behind it.** Fourteen cryptography, security and privacy researchers affiliated with MIT, Cambridge/Edinburgh, Columbia, Microsoft Research, Georgetown, EFF, Tufts, SRI, Harvard/Inrupt, ANU and EPFL. Authors strongly oppose client-side scanning; conflicts: none declared. Partial NSF support to Landau is disclosed. Their authority is technical threat analysis rather than measured deployment performance.

## Facts

- The paper analyses Apple's two-jurisdiction hash inclusion, threshold, second server hash and human review (p 15). It calls the system a proposal; the wording "first production CSS system" must not be read as evidence it actually entered production. Published 2024; repeats Apple's design, checked separately in [[Apple CSAM Detection - Security Threat Model 2021]]. ^f1
- The paper reports "None declared" for conflicts and partial NSF support in its funding section (p 16). Same edition; original disclosure. It does not supply a measured production false-match or confirmed-case series for Apple's system. ^f2

## Views

- Abelson and coauthors argue secret targeting lists and device-side scanning permit expansion to political or other lawful content, while hiding lists conflicts with accountability (pp 14–16). Their claim is an architectural/institutional risk argument, not a break of PSI. ^v1
- They regard cross-jurisdiction corroboration and human review as conditional on Apple's policies, resistance to state pressure and genuine independence of the jurisdictions; insiders or changed thresholds can undermine the promised boundary (p 15). ^v2
- They recommend avoiding CSS in favour of targeted investigative approaches, because protecting society from abuse of scanning remains unresolved (p 16). This is their conclusion rather than an empirical finding that every such system will be abused. ^v3

## Summary

The paper argues that moving detection onto endpoints changes the privacy/security architecture even if message transport remains encrypted. It systematically examines targeting, scanning, reporting, evasion and accountability. Apple's stronger safeguards receive a specific analysis rather than being ignored: multiple database curators, threshold disclosure, an independent second hash and human review reduce some errors but cannot by themselves constrain the authority maintaining the system. The central evidence is the dependency structure of those assurances, not a generic inference that all privacy-preserving matching is impossible.

## Key numbers

- Apple's 30-match boundary is a design parameter repeated by the authors (p 15), not this paper's detection experiment.

## Methods and limits

Peer-reviewed security analysis and synthesis. No controlled field study, no aggregate false-match estimate for GIFCT/Lantern, and no evidence of deployed Apple CSAM outcomes. Earlier preprint and later journal edition are one work.

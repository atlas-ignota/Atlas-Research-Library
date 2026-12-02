---
type: "source"
kind: "paper"
title: "Sounds Vishy: Automating Vishing Attacks with AI-Powered Systems"
author: ["Figueiredo, João","Carvalho, Afonso","Castro, Daniel","Gonçalves, Daniel","Santos, Nuno"]
issued: "2025-08-24"
publisher: "Proceedings of the 20th ACM Asia Conference on Computer and Communications Security"
link: "https://doi.org/10.1145/3708821.3733866"
doi: "10.1145/3708821.3733866"
arxiv: "2409.13793"
license: "Creative Commons Attribution 4.0 International"
bib: "verified"
tier: 1
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI persuasion capability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sounds Vishy: Automating Vishing Attacks with AI-Powered Systems

**Provenance.** Read author-hosted published paper, especially §§3–5 and limitations; fetch-source text downloads/a433a17d52a3a67d.txt. DOI checked with bib. Same work previously titled On the Feasibility of Fully AI-automated Vishing Attacks, arXiv 2409.13793 (September 20, 2024; v2 June 16, 2025), not a separate study. Published PDF: https://syssec.dpss.inesc-id.pt/papers/figueiredo_asiaccs25.pdf.

**Who is behind it.** INESC-ID / Instituto Superior Técnico, Universidade de Lisboa researchers built and evaluated ViKing; FCT and IAPMEI support acknowledged on p.13. Controlled security experiment with author interests in their prototype's utility.

**As-of basis.** Unless an observation date is specified, the following describes the source as published or reaffirmed on 2025-08-24.

## Facts

- Participants played secretaries at a fictional company and received "three randomized phone calls": two benign and one malicious (§4.1, p.5). Original 2025 experiment; 240 retained participants supplied 240 attack observations within 720 calls. ^f1
- Transcript review counted disclosure of supplied fictional sensitive information in "124 out of 240 participants" (§5.1, p.7), rounded to 52%. No real credentials were stolen. ^f2
- Minimal-warning wave disclosed in 46/60 cases; strongest warning still in "20 out of 60 participants" (§5.1, p.7). Original separate-wave comparison; not a workplace incident rate. ^f3
- Among 116 failures, 48 "initiated a callback procedure" (§5.1, p.7). Description means offering a colleague transfer or asking for email to the general company address; bot hung up. It does not demonstrate completed trusted-number verification. ^f4

## Views

- Authors infer AI callers could scale vishing and support awareness training. Their own role-play study supports feasibility, not field effectiveness or equivalence to human attackers. ^v1

## Summary

A commercial language/speech/telephony pipeline persuaded participants to release fictional contact information, credentials or identity data. It used pre-made synthetic voices (§3.3), rather than demonstrating cloning of a familiar employee. Researchers manually coded disclosure. More explicit warnings coincided with fewer disclosures across sequential groups; refusing or redirecting requests stopped specific calls.

## Key numbers

- Recruitment: 1,099 volunteers; 298 completed; 260 approved; 240 retained after additional exclusions (§4.3, pp.6–7). The retained-sample rate excludes dropouts and technical failures.
- Success: 124/240 overall; 46/60 minimal warning; 20/60 strongest warning (§5.1 prose, p.7).
- Forty-eight deferrals among 116 failures. Printed 41.8% does not equal 48/116; preserve counts.

## Methods and limits

Paid English-language Prolific role-play, fictional stakes, sequential samples and substantial selection. No real infrastructure operators or help desks were attacked. Quantities above are stated in prose, avoiding flattened Table 2 alignment. Cost and credibility statements differ between main sections and conclusion; omitted rather than reconciled speculatively.

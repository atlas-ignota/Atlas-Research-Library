---
type: "source"
kind: "post"
title: "Snyk Finds Prompt Injection in 36%, 1467 Malicious Payloads in a ToxicSkills Study of Agent Skills Supply Chain Compromise"
author: ["Beurer-Kellner, Luca","Kudrinskii, Aleksei","Milanta, Marco","Nielsen, Kristian Bonde","Sarkar, Hemang","Tal, Liran"]
issued: "2026-02-05"
publisher: "Snyk"
link: "https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/"
tier: 2
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Snyk Finds Prompt Injection in 36%, 1467 Malicious Payloads in a ToxicSkills Study of Agent Skills Supply Chain Compromise

**Provenance.** Primary scan report; original fetched text checked. It reproduces malicious instructions aimed at AI readers; those specimens were ignored and omitted.

**Who is behind it.** Snyk researchers promoting their scanning/security products. Headline wording overstates what the body labels malicious.

## Facts

- Of 3,984 skills, 534 had critical findings and "36.82% (1,467 skills)" had any security flaw (intro/Findings). As of February 5, 2026; original vendor scan, not 1,467 confirmed malicious payloads. ^f1
- Human review confirmed "76 malicious payloads"; eight remained available at publication (intro). Same date/provenance; discovered artifacts, not verified compromised users. ^f2
- Counts are "deduplicated by author and skill ID"; republishing under another pair is counted again (Findings). Same date; original method. ^f3

## Views

- Snyk argues skills create a software-supply-chain problem because instructions and dependencies inherit agent tool access (discussion). No stated confidence interval. ^v1

## Summary

The report separates intentionally malicious artifacts from insecure benign designs. Its intro names ClawHub and skills.sh, while Findings calls the 3,984-skill set ClawHub; corpus wording is ambiguous. Scanner validation uses curated legitimate and malicious sets, not field-wide predictive accuracy.

## Key numbers

- 3,984 scanned; 534 critical; 1,467 any-severity; 76 confirmed malicious; eight still available (f1–f2).

## Methods and limits

- Rule/model scanning plus human review. No agent versions, approval modes, sandbox configuration, measured end-user damage or containment trial. Distinct artifact counts cannot be read as independent campaigns or compromises.

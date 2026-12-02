---
type: source
kind: webpage
title: "Manage accounts in India"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts-india.html"
tier: 3
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers","Agent compute purchasing and onboarding"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Manage accounts in India

**Provenance.** Read official AWS account documentation, especially customer verification and inheritance; traced its regulatory claim to [[CERT-In Cyber Security Directions - 28 April 2022]]. No issued date displayed.

**Who is behind it.** Commercial cloud provider implementing its stated interpretation of Indian requirements. AWS policy and underlying legal text are separate sources.

## Facts

- India billing/contact details trigger document/name verification before new or continued access (Manage your customer verification information): "check if the document number is valid". Accessed 2026-10-12; original implementation description. ^f1
- AWS explicitly links the process to "Indian Computer Emergency Response Team (CERT-In) regulations" (Create an AWS account, step 5). Same date; provider legal characterization; original directions independently read. ^f2
- Organizations can inherit verification: "when inheritance is active" (Check your customer verification status). Same date; original implementation. ^f3

## Views

- AWS says matching legal documents are needed for these covered accounts; it does not claim fresh human authentication for every deployed workload. ^v1

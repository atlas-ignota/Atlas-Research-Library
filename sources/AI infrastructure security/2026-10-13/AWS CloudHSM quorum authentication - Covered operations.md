---
type: source
kind: webpage
title: "Set up quorum authentication for AWS CloudHSM admins using CloudHSM CLI"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://docs.aws.amazon.com/cloudhsm/latest/userguide/quorum-auth-chsm-cli-first-time.html"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Set up quorum authentication for AWS CloudHSM admins using CloudHSM CLI

**Provenance.** Official implementation documentation, followed from a search for commercial multiparty authorization.

**Who is behind it.** AWS documents its own service. No deployment at a named frontier developer is identified.

## Facts
- Configurable admin quorum: "You can choose any value from two (2) to eight (8)" (Step 2). As of 2026-10-13; original documentation; bounded by available admins. ^f1
- The operation table explicitly includes "key wrap" and "key sign" (Quorum minimum values). As of access; original. Other listed operations concern users, trust anchors, and key management. ^f2

## Views
- No comparative security assessment or RAND-level claim is made. ^v1

---
type: source
kind: webpage
title: "Model sources and license agreements"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-choose.html"
accessed: 2026-10-19
tier: 3
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Model sources and license agreements

**Provenance.** Official SageMaker AI developer documentation, found in a search for managed open-model safeguards; retrieved and read on 2026-10-19. No publication date shown.

**Who is behind it.** AWS describes its own deployment workflow. This is product documentation, not an enforcement audit.

## Facts

- Some models have a deployment gate: "Some JumpStart foundation models require explicit acceptance of an end-user license agreement (EULA) before use." (End-user license agreements). As of 2026-10-19; original workflow documentation. ^f1
- The SDK default is "False by default" for `accept_eula` (EULA acceptance when deploying a JumpStart model). Same as-of date; original. Applicable licences come from each model provider; the page includes AUP acceptance in the Studio Classic workflow. ^f2

## Views

- AWS assigns review and compliance with model licences to the customer (Licenses and model sources); no assurance of behavioral compliance is given. ^v1

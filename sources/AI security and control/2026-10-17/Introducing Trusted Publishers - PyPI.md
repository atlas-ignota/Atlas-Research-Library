---
type: "source"
kind: "post"
title: "Introducing 'Trusted Publishers'"
author: ["Ingram, Dustin"]
issued: "2023-04-20"
publisher: "Python Package Index Blog"
link: "https://blog.pypi.org/posts/2023-04-20-introducing-trusted-publishers/"
accessed: "2026-10-17"
tier: 3
areas: ["AI security and control"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Introducing 'Trusted Publishers'

**Provenance.** Original launch post read on official page; helper HTTP 429.

**Who is behind it.** PyPI administrator. Google Open Source Security Team funded the work; Trail of Bits performed much development, stated in acknowledgements.

## Facts

- Trusted publishing launched April 20, 2023: "Starting today, PyPI package maintainers can adopt a new, more secure publishing method" (Opening; as of 2023-04-20; original reporting). ^f1

- The method removes stored credentials from the publication workflow: "short-lived, tightly-scoped API tokens" (About trusted publishing; as of 2023-04-20; original reporting). ^f2

## Views

- Ingram recommends optionally restricting trusted publication through GitHubEnvironments and manual approval. ^v1
